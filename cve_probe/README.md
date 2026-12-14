# cve_probe

Read-only probe answering one narrow question per critical CVE: is this host exploitable
right now, and through what? It is not a scanner. It only knows the CVEs described in
`rules/*.json` and gathers exactly the evidence those rules need.

Why it exists: package-based CVE scanners report thousands of matches per host. The handful
of CVEs that actually got our clients hacked (kernel local privilege escalations, PHP RCE)
need a different question: running kernel vs installed, module blacklists, sysctl
mitigations, PHP inside containers, php.ini hardening, end-of-life branches with no fix,
compromised CA roots still present in a trust store.

Constraints: Python 3.5 syntax, standard library only, runs as root, changes nothing.
Kernel modules are never loaded (`modprobe` is used with `-n` only).

## What it detects

The complete current scope is the rule set in `rules/`. Nothing outside this table is checked.

| family | ids | what | kind |
|--------|-----|------|------|
| `copy-fail` | CVE-2026-31431, CVE-2025-39964 | Copy Fail: AF_ALG `algif_aead` (plus `algif_skcipher`/`algif_hash` for the 2025 bug) local privilege escalation | kernel |
| `dirty-frag` | CVE-2026-43284, CVE-2026-43500, CVE-2026-46300 | Dirty Frag / Fragnesia: XFRM ESP (`esp4`/`esp6`) and RxRPC page-cache write, local privilege escalation | kernel |
| `ipv6-frag-escape` | CVE-2026-53362 | IPv6 UDP send path heap overflow, local privilege escalation / container escape, in CISA KEV | kernel |
| `ebt-snat` | CVE-2026-53266 | ebtables SNAT ARP rewrite into spliced file pages, local privilege escalation | kernel |
| `tcp-ireq-opt-uaf` | CVE-2026-98432 | IPv4 TCP request socket IP-options use-after-free, remote and unauthenticated on any listening port; firewall drop of TCP with IP options counts as mitigated | kernel |
| `php2shell` | CVE-2026-109618, CVE-2026-109619 | PHP2Shell: unauthenticated remote code execution in PHP HTTP SAPIs, on the host and inside containers | php |
| `emudhra-ca` | EMUDHRA-CA-2026 (USN-8944-1/2, DSA-6572) | eMudhra CA key compromise: `emSign ECC Root CA - G3` or Sectigo `AAA Certificate Services` still in a trust store, host and containers | trust_store |
| `brotli-decoder` | CVE-2026-111497 | Node2Shell: Brotli decoder overflow, remote code execution; running Node.js/Bun binaries (vendored copy) on host and in containers, plus the system libbrotli in every root | runtime |
| `nginx2root` | CVE-2026-123007, CVE-2026-123633, CVE-2026-123634, CVE-2026-121810, CVE-2026-113425 | NGINX2Root: nginx HTTP/2, HTTP/3, resolver and mail proxy memory corruption, remote code execution as the worker user; running nginx on host and in containers, judged by package, configuration and who can reach the ports | runtime |
| `sshhole` | CVE-2026-123158 | OpenSSH sshd password authentication bypass on musl libc without PAM (Alpine), in CISA KEV; running sshd on host and in containers, judged by the libraries it has mapped, package, `PasswordAuthentication` and who can reach the port. glibc builds report `not_applicable` | runtime |
| `ruby2shell` | CVE-2026-132825 | Ruby2Shell: heap overflow in Ruby string case conversion, remote code execution reported for Rails and Sinatra; running Ruby interpreters on host and in containers (rbenv, RVM, images, distro packages, GitLab's bundled Ruby), critical when the process holds a listening TCP or Unix socket | runtime |

`--only <family>` or `--only <id>` restricts a run to one row. When a rule file is added, add its row here.
CVEs that were assessed and deliberately left out, with the reason, are listed in `NOT_COVERED.md` in
the source repository.

## Usage

```
/opt/microdevops/cve_probe/cve_probe.py            # text report, exit code per severity
/opt/microdevops/cve_probe/cve_probe.py --json     # machine-readable report
/opt/microdevops/cve_probe/cve_probe.py --all      # text report including ok findings
/opt/microdevops/cve_probe/cve_probe.py --only php2shell --only CVE-2026-31431
/opt/microdevops/cve_probe/cve_probe.py --kernel-only | --php-only
/opt/microdevops/cve_probe/cve_probe.py --json --facts   # add raw kernel/php facts
/opt/microdevops/cve_probe/cve_probe.py --severity exposure   # weigh findings by exposure, see below
```

Exit codes, meant for cmd_check_alert `severity_per_retcode`:

| exit | severity | statuses |
|------|----------|----------|
| 0 | ok | fixed, not_applicable |
| 1 | probe error | could not run (not root, bad rules) |
| 2 | minor | mitigated |
| 3 | major | reboot_pending, stale_workers, host_managed, unknown, restricted; vulnerable for a rule that sets `severity` (trust store) |
| 4 | critical | vulnerable |

Statuses:

- `vulnerable` - no fix installed, no mitigation in place.
- `mitigated` - unpatched, but the attack path is closed: module blocked via modprobe.d
  `install ... /bin/false`, module files absent for the running kernel, sysctl set, a
  netfilter rule from the rule file active on the right hooks, or the php.ini mitigation applied.
- `reboot_pending` - a fixed kernel is installed, the running one is not.
- `stale_workers` - fixed PHP binary on disk, running processes started before it.
- `host_managed` - running inside an LXC/Incus container: the kernel is vulnerable by version
  but belongs to the host, and host-side mitigations are not visible from here.
- `restricted` - vulnerable and configured for the bug, but the firewall accepts the listening
  ports only from particular sources or interfaces (a CDN, an office range), or the service
  listens on loopback or in a container that publishes no port. Not proven safe: the allowed
  sources can still attack, and the list has to stay correct.
- `unknown` - no evidence either way (no changelog, no table entry, built after disclosure).
- `fixed`, `not_applicable`.

## Severity modes

`--severity default` (also when the argument is absent) is the table above: a `vulnerable`
finding is critical unless its rule sets a lower severity. Monitoring uses it. `--severity exposure` keeps every finding and status
and changes only the severity of `vulnerable` findings: it can lower them from critical to
major, never below, and never touches another status. The JSON always carries both
(`severity_default`, `severity_exposure`, `vector`, `severity_reason` per finding; both overall
severities and exit codes, `severity_mode` and `host_exposure` at the top), so one run serves
both views. Text output in default mode is unchanged.

Each rule states how its bug is exploited (`vector`, per family or per CVE, and on the
`library` block): `remote` (the attacker sends something over the network), `local` (must
already run code on the host), `library` (vulnerable code installed, no exposed consumer
found), `trust` (needs a position in the network path). A rule that does not say is `remote`.

| vector | host | exposure severity |
|--------|------|-------------------|
| remote | a judged port is open to any source | critical |
| remote, `through_proxy` | a judged port is accepted from particular sources, and a proxy in front is shown or cannot be excluded (see "Proxy in front") | critical: a load balancer or CDN forwards an ordinary request |
| remote, `through_proxy` | all judged ports limited to named sources, no sign of a proxy in front | major |
| remote, not `through_proxy` | all judged ports limited to particular sources | major |
| remote | no accept rule, or no listener | major |
| local | an entry point for foreign code exists | critical |
| local | none found | major |
| library, trust | any | major |

`through_proxy` says whether the attack survives a reverse proxy: true for bugs carried in a
request (PHP, Ruby, Brotli), false for protocol-level ones (TCP options, HTTP/2 framing, ssh).
A remote rule that does not say is treated as true.

Ports judged for a remote finding: the process's own non-loopback TCP listeners; if it listens
only on loopback or a Unix socket (an application server behind nginx), or for a kernel bug,
every non-loopback TCP listener of the host. For a request-level bug the host's other web
listeners are judged as well when the process's own ports are closed by the firewall or limited
to named sources: an application bound to all addresses behind a local nginx is reached through
nginx, the same as one bound to loopback. Each port goes through the same walk of the input
firewall rules as described under Reachability below.

Entry points for foreign code, any one of which keeps a local bug critical. They are the ways a
stranger may get code running on the host; a trusted but unprivileged user is not one.

1. a service other than the host's sshd open to any source;
2. a service accepted from particular sources whose class is an entry class (see the classes
   below); for web, application and unknown only when something shows or may hide a proxy in
   front (see "Proxy in front" below), for transfer only when a source has no name;
3. a published Docker/podman container with a published port that is an entry point by the
   table below; any container of a runtime that cannot be judged (Kubernetes pods);
4. a running LXC/Incus guest on this kernel that has an entry point itself by the rules above.
   The host judges each guest from outside, read-only, without running anything in it, through
   the guest's init process: its oldest process started from outside the guest, never a process
   of a container nested in it. It reads the guest's processes by their cgroup, its listening
   sockets and routes from `/proc/<pid>/net`, its firewall by `iptables-save` or
   `nft list ruleset` in its network namespace (only when the kernel module is already loaded),
   its ufw comments and web server configuration from its root, and its socket units by
   `systemctl` inside it. Containers in the guest are judged like the host's; another network
   namespace in the guest that is not a recognised container counts. A guest whose init cannot
   be found or read counts. Virtual machines run their own kernel and are not guests.
   `host_exposure.guests` lists each guest with its verdict and the init pid it was read through.

A remote kernel bug is judged on the guests' listening ports as well as the host's: they reach
the same kernel.

Operator confirmation. Some protection the probe cannot judge reliably, such as HTTP basic auth
in front of an application, can be stated by hand in `cve_probe_exposure.json` next to the probe
(`--exposure-file` for another path; the package ships `cve_probe_exposure.json.example`):

```json
{"authenticated_ports": [
  {"ports": [80, 443],
   "reason": "Redmine behind nginx basic auth, agreed with the customer 2026-12-01",
   "until": "2027-06-01"}
]}
```

It says that requests to the application behind those ports need authentication. In exposure
mode only, a confirmed port is not an entry point (a published container port with that host
port neither), and a bug carried in an ordinary request (`through_proxy`) does not count it as a
way in; the reason text says "confirmed by operator". Bugs in the server that parses the request
before authentication (nginx2root, sshhole) and remote kernel bugs ignore it. Every entry needs
ports, a reason and an `until` date at most a year ahead; an expired or invalid entry, or a
broken file, is ignored and reported (a warning line in the text output,
`host_exposure.confirmations` in JSON), so a mistake never lowers a verdict. When the host judges
an LXC/Incus guest it reads the guest's own `/opt/microdevops/cve_probe/cve_probe_exposure.json`.
Default mode ignores the file.

A published container port is judged by how it reaches the container, read from the rules and
processes present; `host_exposure.containers[].ports` carries the result per port.

| how the port is published | state |
|---------------------------|-------|
| a `docker-proxy` socket on the host and no DNAT rule: Docker does not manage the firewall (`"iptables": false`), the packet takes the input hook | the state of that host port from the firewall walk: open, limited to particular sources, or no accept rule; a loopback bind is closed |
| a DNAT rule with a loopback destination | closed |
| any other DNAT rule: Docker or podman manages the firewall, the packet takes the forward hook | open, sources not evaluated |

An open port counts by the class of what listens inside the container; a port limited to
particular sources counts like any such listener, proxy evidence included; a closed one does not
count.

CI runners and build agents, and login accounts that are not administrators (normal uid, real
shell, usable password or `authorized_keys`, not in `sudo`/`wheel`/`admin`, not named in
sudoers), are collected and listed in `host_exposure` (`ci_runners`, `non_admin_accounts`) but
are not entry points: the people behind them are trusted users, like those who log in over ssh.

Service classes, by executable name; where the name is ambiguous the command line or path
decides. `host_exposure.listeners` carries the class and the evidence per port.

| class | open to any | limited sources | members |
|-------|-------------|-----------------|---------|
| admin | no | no | `sshd` |
| data | entry point | no | databases, caches and their sentinels, search, storage, queue and secrets daemons: `mysqld`, `mariadbd`, `postgres`, `redis-*`, `valkey-*` (also `redis-check-rdb`, the same binary), `keydb-server`, `memcached`, `mongod`, `mongos`, `clickhouse`, `etcd`, `consul`, `minio`, `proxysql`, `pgbouncer`, `slapd`, `gluster*`, `nsq*`, `searchd`, `typesense-server`, `gearmand`, `bao`, `vault`; RabbitMQ (`beam.smp` with rabbit on its command line); Kafka, ZooKeeper, Elasticsearch, OpenSearch, Cassandra (`java` by main class) |
| system | entry point | no | mail, name, time, print and RPC daemons, VPN and proxies that only relay, hypervisor APIs and consoles, monitoring servers and agents: Postfix `master`, `exim4`, `dovecot`, `cyrus-master`, `pop3d`, `imapd`, `rpcbind`, `systemd-resolved`, `named`, `unbound`, `dnsmasq`, `aardvark-dns`, `chronyd`, `ntpd`, `cupsd`, `hfaxd`, `openvpn`, `pptpd`, `danted`, `squid`, `tinyproxy`, `3proxy`, `xinetd`, `qemu-system-*`, `lxd`, `incusd`, Kubernetes node and control plane binaries (`kube-apiserver`, `kubelet`, `k3s`, `kubelite`, `k0s`, `kube-proxy`, `kube-scheduler`, `kube-controller-manager`, `containerd`, `calico-node`, `cilium-*`, `coredns`, MicroK8s `cluster-agent`; their pods count as containers), `epmd`, salt master and minion, `zabbix_*`, `netdata`, `vmagent`, VictoriaMetrics servers, `victoria-logs`, `loki`, `alertmanager`, `promtail`, `telegraf`, `vector`, `fluent-bit`, `filebeat`, `alloy`, `*_exporter` |
| web | entry point | entry point | `nginx`, `apache2`, `httpd`, `caddy`, `traefik`, `envoy`, `varnishd`, `php-fpm` and other `php`, `node`, `bun`, `deno`, `ruby`, `python`, `perl` (also versioned names such as `php7.1`), `uwsgi`, `gunicorn`, `dotnet`, `grafana`, `centrifugo`, `binom-observer`, `jsvc`, other `java` and `beam.smp`, `asterisk` (telephony), Kannel `bearerbox`/`smsbox` (messaging gateway), `evostreamms` (media server), `coolwsd` (document server) |
| application | entry point | entry point | a name not listed whose executable is under `/srv`, `/opt`, `/home`, `/var/www`, `/usr/local`, `/app`, `/data`, or runs in a container: a deployed application |
| transfer | entry point | entry point only when a source has no name | services whose purpose is that others write files onto the host: `proftpd` (FTP and SFTP ports alike), `vsftpd`, `pure-ftpd`, `syncthing` |
| exec | entry point | entry point | services that run commands by design: `olivetin`, `dockerd` on TCP, `webhook`, `pinokio` |
| unknown | entry point | entry point | everything else: a name not listed, run from a system path. The list worth a human look |

Proxy in front. A service of class web, application or unknown that is accepted only from
particular sources is reached by strangers only when one of those sources forwards their
requests. The probe looks for evidence instead of assuming it; the same judgement decides a
request-level remote bug on such a port and whether the port is an entry point for a local bug.
`host_exposure.listeners` carries `admitted` (the source names), `unnamed_sources` and
`proxy_evidence` per port; reason texts carry counts and the matched word only, never names.

| evidence, in this order | read from | verdict |
|-------------------------|-----------|---------|
| a CDN or protection service named in the ufw rule comment: `cloudflare`, `cf`, `bunny`, `fastly`, `akamai`, `cloudfront`, `sucuri`, `ddos-guard`, `stackpath`, `qrator`, `imperva`, `incapsula`, `gcore`, `keycdn`, `cdn77`, `cdn`, `waf`, as a whole word | `/etc/ufw/user.rules`, `user6.rules` (ufw keeps comments only there) | proxy in front: critical, entry point |
| the web server takes forwarded client addresses from a source admitted to the port: nginx `set_real_ip_from` or `proxy_protocol` on the `listen`, Apache `RemoteIPTrustedProxy`/`RemoteIPInternalProxy`, GitLab `trusted_proxies`/`real_ip_trusted_addresses` | configuration files | proxy in front: critical, entry point |
| the listener is `php-fpm` | process | FastCGI is always served through a web server: critical, entry point |
| a source nothing names: no ufw, a rule without a comment whose address no other rule names, an ipset, an interface | firewall rules | may be a proxy: critical, entry point (the cautious assumption) |
| every source named, none of the above | | limited to named sources, no sign of a proxy: major, not an entry point |

A source is named only when the address the loaded rules accept is found in `user.rules` with a
comment, so a stale file names nothing. The host's own addresses and private networks on its
bridge and container interfaces need no name. A host name in a comment is not evidence, and
neither is a role word such as `proxy` or `lb`: such a server is usually admitted as a client.
Exec services, and telephony, messaging and document servers, count as entry points whoever is
admitted: a named source such as a SIP trunk, an SMS centre or the web application in front
relays content from anyone. A media server follows the names like a web service, since its
streams come from the devices admitted to it. A transfer service (FTP, syncthing) limited to
named sources is not an entry point either: its users are those sources.

Forwarders count by what they carry. `haproxy` is judged per bound port from its configuration
(the `-f` files of the master process; the worker is chrooted): mode http with servers is web;
a section serving only haproxy's own stats or metrics is system; mode tcp is data only with
positive evidence, a database health check (`option mysql-check`, `pgsql-check`, `redis-check`,
`tcp-check` with Redis or SQL commands) or every backend server on a well-known data port,
because tcp mode also passes TLS through to web servers. An unreadable configuration or a port
not found in it counts as web. `docker-proxy`, podman's `conmon` and DNAT-published container
ports take the class of the process listening inside the container. A published port on which
nothing listens inside the container, read from the container's socket table, is not an entry
point; when the container or its listener cannot be found the port is unknown and counts.

What the probe sees is an upper bound: a provider firewall or NAT in front of the host may
close what looks open. Every doubt counts as exposed: no firewall, an accept under a
condition the probe does not evaluate (packet marks on Kubernetes nodes, for example), an
unknown process, an unreadable sudoers. A closed host is never ok because it is closed.

## What it looks at

Kernel (`kind: kernel` rules):

1. Upstream range: kernels before the regression (`affected_from`) are `not_applicable`, kernels
   from an upstream release that already contains the fix (`affected_before`) are `fixed`, e.g. a
   7.0 HWE kernel for a bug fixed upstream in 6.19. Everything in between goes through 2 to 4.
2. Running kernel package changelog containing the CVE id. On Ubuntu that changelog lives in
   `linux-modules-*`, on Debian in `linux-image-*`, on RHEL family in `rpm -q --changelog`.
3. Per-distro fixed-version table from the rule, compared with a dpkg-compatible comparator.
4. Kernel build date (`uname -v`) before the disclosure date means vulnerable.
5. Mitigations: `modprobe -n -v` per module, `/etc/modprobe.d`, `modules.builtin`,
   `/proc/modules`, sysctl values. Built-in or loaded modules cannot be mitigated.
6. Firewall mitigations (`firewall_mitigations` in the rule): `nft list ruleset` (ip/inet
   families) and `iptables-save` / `iptables-legacy-save`, parsed into rules reachable from the
   input, forward and prerouting hooks, including chains entered through unconditional jumps
   (ufw, DOCKER-USER). Each tool runs only when its kernel backend (`nf_tables`, `ip_tables`) is
   already loaded, so the listing never autoloads a module. A rule counts only if nothing before
   it in its chain can accept the packet (an accept rule, or a jump into a chain containing one;
   `ct state established accept` passes a retransmitted SYN, and a loopback accept passes local
   users) and if it is not limited by port, interface or address. It must cover `input`, plus
   `forward` when other network namespaces with interfaces exist (containers of any kind, whose
   traffic is routed past INPUT); a `prerouting` rule covers both. Inside an LXC/Incus container
   the container's own ruleset is checked and turns `host_managed` into `mitigated`.
7. Newest installed kernel, for `reboot_pending`.
8. Exposure hints (`exposure` in the rule, currently only `mptcp`): `net.mptcp.enabled` and the
   MPTCP listening sockets from `ss -Mln`, appended to every non-fixed finding as evidence.
   They never change the status; the public CVE-2026-98432 exploit needs an MPTCP listener and
   Go 1.24+ daemons open one by default, so this tells the operator how exposed the host is.

PHP (`kind: php` rules), discovered from running processes, not from installed packages:

1. Walk `/proc` for `php-fpm*`, `php-cgi*`, `frankenphp`, `lsphp*`, `apache2`/`httpd` with
   `libphp` mapped. CLI processes are ignored (PHP2Shell needs an HTTP SAPI).
2. Container id from `/proc/PID/cgroup`; works for Docker, podman, containerd/k8s, k0s.
   Names are decorated via `docker`/`podman`/`crictl` when present, never required.
   Processes of LXC/Incus guests (cgroup `/lxc.payload.<name>`, `/lxc/<name>`) are skipped on
   the host, together with anything nested inside them: the guest runs its own probe. The
   skipped guest names are printed in the header and in `--facts`.
3. Version and ini from `php-fpm -v` / `php-fpm -i`, executed inside the container with
   `nsenter -t PID -m -u -p`, so what is reported is what actually serves requests.
4. Package evidence read from `/proc/PID/root`: dpkg status and changelog (distro or
   deb.sury.org), apk database (Alpine). Official `php:*` images have no package, so the
   upstream version is compared.
5. Staleness: binary mtime newer than process start, or exe deleted.

Trust store (`kind: trust_store` rules), for CA compromises such as eMudhra 2026:

1. The host bundle (`/etc/ssl/certs/ca-certificates.crt`, RHEL
   `/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem`, `/etc/ssl/cert.pem`) and the bundle of
   every container found via `/proc/PID/cgroup`, read through `/proc/PID/root`. Containers
   without a bundle (pause, distroless) are skipped, as are LXC/Incus guests and containers
   nested in them.
2. Every certificate in the bundle is SHA-256 fingerprinted and compared with the rule's list,
   so a manual removal (`!` in `/etc/ca-certificates.conf`, RHEL blocklist) counts as fixed
   without any version table. Any listed root present means `vulnerable`.
3. A vulnerable trust store is major, not critical (`severity` in the rule): using it takes a
   process that makes outgoing TLS connections and checks them against this bundle, a position
   in the network path, and a forged certificate.
4. A container whose bundle nothing can read is `not_applicable`: every process running in it is
   a server that verifies peers only against a CA file named in its own configuration
   (`redis-server`, `redis-sentinel`, `valkey-server`, `valkey-sentinel`, `keydb-server`,
   `memcached`) or an init helper or idle shell (`tini`, `dumb-init`, `docker-init`, `pause`,
   `s6-*`, `sh`). The host's own store never qualifies: a host always has clients.
5. The remedy names the fix for what the finding covers: the package or
   `/etc/ca-certificates.conf` for a host, a newer image for containers (`remedy_container`).
6. Not covered: trust stores bundled by runtimes (Java cacerts, Node, Python certifi).

Runtime (`kind: runtime` rules), for libraries vendored into runtime binaries such as Brotli in
Node.js:

1. Walk `/proc` for the executables named by the rule (`node`, `nodejs`, `bun`), on the host and
   in containers (not in LXC/Incus guests), grouped per container and binary. The version comes from the binary's own
   `--version`, executed inside its namespaces with `nsenter`, and is compared per release line;
   end-of-life lines are `vulnerable` with no fix. A process that has the system library mapped
   (`/proc/PID/maps` contains the rule's `soname`, as distro builds do) takes the library's verdict
   instead of the vendored one. A fixed binary under processes started before it was installed is
   `stale_workers`.
2. A vulnerable runtime holding a listening TCP or Unix socket is `vulnerable`; one without is
   `unknown`, because exposure then depends on what the code decodes (fetch responses, zlib on
   untrusted data).
3. The system library package (`libbrotli1`, `brotli-libs`, `brotli`) is read in the host root and
   every container root via dpkg status, apk db or host `rpm -q`, compared with the per-distro
   table or, without one, with the upstream fix of its branch. One finding per status across host
   and containers, like the trust store. Roots where the library file exists but no package
   database can be read (rpm-based images on a dpkg host, images without a package manager) are
   reported in `--facts` and `--verbose` only.

4. Package changelog first: when the changelog of the installed package (deb
   `changelog.Debian.gz` in the instance's root, `rpm -q --changelog` on an rpm host) names the
   CVE id, the runtime or library is `fixed` for that CVE, whatever the tables say. No entry or
   no changelog (Alpine, images with stripped docs) proves nothing and the tables decide.
   Runtimes shipped as distro packages (nginx): rules with `fixed_packages` or `fixed_upstream`
   on the runtime judge the package of the running binary by the distro table (keyed by distro id, or `rpm`
   with the major release for the RHEL family; `null` means the vendor has released no fix), and third-party builds (`third_party_re`: sury, nginx.org) or
   unlisted releases by the upstream fix of their branch. A package whose upstream version differs
   from what the running binary reports is ignored: the binary was replaced by hand. A package
   from another upstream branch than the distro's fixed version (a PPA, a mainline image on an
   Alpine base) is not compared with the distro table either.
5. Configuration conditions (`requires_config` per CVE): the runtime's main configuration file
   (the path after `config_arg` on the process command line, else the first existing of
   `config_files`) is read from the instance's root with its `include` directives followed;
   nothing is executed. Every regex must match for the CVE to apply, otherwise the finding is
   `mitigated`, or the CVE's `config_absent_status` (`not_applicable` for features that were
   simply never configured, such as the mail proxy). This is the configuration on disk: an edited but not reloaded file is reported
   by its content, not by what the running master loaded.
   A directive that switches the feature off (`mitigated_if_config`, unless `unless_config` also
   matches, e.g. `PasswordAuthentication no` with no `yes` anywhere) gives `mitigated`. Include
   syntax other than nginx's is set per runtime with `config_include_re`.
   Build conditions (`requires_mapped`, `exempt_if`): regexes over `/proc/PID/maps` of the running
   process decide whether this build is the affected one at all, e.g. musl libc mapped and PAM
   not in use; otherwise the finding is `not_applicable` before anything else is checked.
6. Reachability: with the configuration present, each non-loopback TCP listener (only the ports
   whose `listen` carries `listen_param`, e.g. `http2`, when that can be told) is walked through
   the input hook of every table (iptables-save, ip6tables-save, nft) as a new connection from
   an outside interface. An accept with no source condition, an accept policy, or anything the
   probe cannot evaluate means open to any source: `vulnerable`. Only source-limited accepts
   (`-s`, ipset, `ip saddr`, or an interface without a default route), accepts limited to a
   non-public destination that traffic from outside cannot reach (`-d` or `ip daddr` with a
   private, shared or link-local range holding none of the addresses on the default-route
   interfaces, such as a node-local DNS address), or none at all: `restricted`. A drop limited
   to a destination is not evaluated. Cilium's `CILIUM_INPUT` accept "cilium: ACCEPT for proxy
   traffic" is skipped: it matches only packets Cilium redirects to its own proxy sockets, and it
   is recognised by its comment because an older host iptables lists it without the mark match.
   Any other accept that matches a packet mark is not evaluated, so it counts as open.
   An accept matching a destination-port ipset (`--match-set <set> dst`, kube-proxy's health-check
   and node ports) is skipped for a port not in the set, read with `ipset list` when `ip_set` is
   already loaded. Without an ipset tool on the host, the binary of a process in the same network
   that has one (kube-proxy, a Cilium or Calico agent) is run in that process's mount namespace.
   A port in the set counts as open, and so does a set that cannot be read; the evidence then
   says so. IPv6 is checked when the host has a global IPv6 address. Containers: a DNAT or
   docker-proxy rule to the container address, or a runtime other than Docker/podman, counts as
   open; a Docker/podman container that publishes nothing is `restricted`.

## Rule files

One JSON file per CVE family in `rules/`. Entries under `cves` are keyed by CVE id, or by an
advisory-style id when no CVE exists (`EMUDHRA-CA-2026`). Keys:

```
family, title, kind (kernel|php|trust_store|runtime), references[], public (YYYY-MM-DD), remedy,
remedy_container (trust_store rules), severity (of vulnerable findings; critical when absent),
vector (remote|local|library|trust), through_proxy (true|false, remote rules)
cves: { "CVE-...": { public, affected_from, affected_before, modules[], sysctl_mitigations[],
                     firewall_mitigations[], exposure[], not_affected_distros{}, fixed{}, mitigations[] } }
```

Family-level `modules`, `sysctl_mitigations`, `firewall_mitigations`, `exposure`, `affected_from`,
`fixed` and `remedy` apply to every CVE unless the CVE overrides them. `remedy` is appended to
vulnerable findings.

`firewall_mitigations` entries are `{"tool": "nft"|"iptables", "match": regex, "unless": regex}`
applied to one rule line as `nft list ruleset` or `iptables-save` prints it (iptables saves
`--u32` in hex: `0x0>>0x18&0xf=0x6:0xf`). `match` must include the verdict; `unless` rejects
port-limited variants.

Kernel `fixed` tables, keyed by distro id (`ubuntu`, `debian`) or family (`rpm`):

```
"ubuntu": [ {"match": "^6\\.8\\.0-\\d+-(generic|lowlatency)", "fixed": "6.8.0-117"} ]
"debian": [ {"release": "12", "match": "^6\\.1\\.", "fixed": "6.1.170-1"} ]
"rpm":    [ {"match": "^6\\.12\\.0-124\\.", "fixed": "6.12.0-124.55.1.el10_1"},
            {"match": "^6\\.12\\.0-", "fixed": "6.12.0-124.55.1.el10_1"} ]
```

`match` is a regex over `uname -r`; entries are tried in order, so put specific streams
before catch-alls. `"fixed": null` means the vendor lists the series as vulnerable with no
fix released (the kernel is reported vulnerable regardless of version). The compared string is the Ubuntu ABI (`6.8.0-107`), the Debian package
version from `/proc/version`, or the RHEL version-release without arch.

Trust store rules: `certs` per entry (`name`, `sha256` fingerprint, optional `files` as named
in `/etc/ca-certificates.conf`) and a `remedy` sentence printed with the finding.

Runtime rules: `runtimes` keyed by name (`exe` regex over the basename, `version_arg`,
`version_re`, `fixed` per major line, `eol_lines`, `not_affected_before`, `packages` per family,
`config_arg`, `config_files`, `config_include_re`, `variants[]` (recognised by a `file` marker in the instance's root or a `banner` regex over the
version output; `label`, own `remedy`, optional `name` and `version_re` for the product's own version,
optional `fixed` per core branch for products that backport without changing the core version: the
runtime shipped inside a product with its own lifecycle, e.g. ingress-nginx, OpenResty), `fixed_packages` per distro release, `fixed_upstream` per branch, `third_party_re`;
`no_listener_text` for the `unknown` finding of a vulnerable runtime without a listening socket;
per CVE `affected_from`, `requires_config[]`, `config_absent_status`, `mitigated_if_config`, `unless_config`,
`requires_mapped[]`, `exempt_if{mapped, config}`, `listen_param`, `listen_all_if`, `exposure[]`)
and `library` (`packages`
per family, a name or list of names, `soname`, `fixed_upstream` per branch, `fixed_packages` per distro release, `rpm`
keyed by major release, its own `remedy`). Distroless images are read via `dpkg/status.d`.

PHP rules: `fixed_upstream` per branch, `eol_branches`, `fixed_packages` per origin
(`sury` per branch, distro id per release per source package), and per-CVE `mitigations`
as ini conditions (`equals` or `in`, optional `branch_min`).

Adding a CVE: copy the closest rule file, fill the tables from the vendor pages listed in
`references`, ship the package. No code change needed unless a new kind of evidence is required.

Sources for the tables: `https://ubuntu.com/security/CVE-...`,
`https://security-tracker.debian.org/tracker/CVE-...`,
`https://access.redhat.com/hydra/rest/securitydata/cve/CVE-....json`,
`https://launchpad.net/~ondrej/+archive/ubuntu/php/+packages`.

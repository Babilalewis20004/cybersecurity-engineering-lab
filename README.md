# Cybersecurity Lab: Secure Infrastructure to Incident Response

**Engineering report | Four-day practical lab | Completed 24 December 2026**

**Outcome: GO for a controlled, isolated lab; not a production-security certification.**

## Executive summary

This project demonstrates an end-to-end cybersecurity engineering workflow on resource-constrained hardware. I built and hardened two Ubuntu virtual machines, deployed my Football Hub Django application behind a restricted HTTPS reverse proxy, validated network controls through packet analysis, and used my SIEM-HUB application to ingest authentic lab logs, detect an authorised network scan and resolve an incident.

The project combines infrastructure security, application security, network engineering, software supply chain security and security operations. Rather than relying on fabricated attack datasets, the investigation used logs generated during an explicitly authorised firewall-policy exercise.

| Result | Observed outcome |
|---|---|
| Infrastructure | Two hardened Ubuntu VMs on a private host-only network |
| Application exposure | SSH and HTTPS reachable from the management host; backend, database and cache inaccessible remotely |
| SIEM dependency security | 15 backend and 8 frontend reported vulnerabilities reduced to 0 in subsequent audits |
| Software supply chain | 50 wheel files in the offline-install wheelhouse; 2 locally built from checksum-verified source archives |
| Evidence ingestion | 12 real records: 10 firewall blocks and 2 Nginx access records |
| Detection and response | 1 threshold alert, 1 incident, documented investigation and resolution |

**Engineering decisions:** Native services rather than a full container stack; deny-by-default inbound policy; temporary, narrow test authorisations; original event timestamps preserved; no automatic containment; no ML training on an inadequate dataset.

**Repositories:** [football-hub-django](https://github.com/Babilalewis20004/football-hub-django) and [SIEM-HUB](https://github.com/Babilalewis20004/SIEM-HUB). Both were existing projects reused as the application and monitoring layers. This report documents the lab deployment and validation, not the original development of every feature.

**Evidence basis:** Command transcripts, configuration checks, packet-capture screenshots and dashboard screenshots supplied during the exercise. The final checks were reported as passed by the operator; their exact final output was not supplied. No independent penetration test or production audit is claimed.

<!-- pagebreak -->

## 1. Environment, architecture and scope

### Hardware and software

| Component | Configuration |
|---|---|
| Physical host | Windows 10; Intel Core i5-3320M (2 cores / 4 threads); 16 GB RAM |
| Hypervisor | Oracle VirtualBox 7.2.24; host-only network with DHCP disabled |
| Server VM (labsrv) | Ubuntu Server 24.04.5 LTS; 192.168.56.10/24 |
| Client VM (labclient) | Ubuntu Server 24.04.5 LTS; 1 vCPU, 2 GB RAM, 10 GB ext4 disk; 192.168.56.20/24 |
| Management host | 192.168.56.1/24 over VirtualBox host-only Ethernet |
| SIEM host | Windows loopback; Python 3.12.10, Node.js 24.18.1, npm 11.16.0 |

### Logical topology

```text
        Windows management / analyst workstation
        192.168.56.1 | SIEM on 127.0.0.1
                       |
             VirtualBox host-only network
                 192.168.56.0/24
                  /                  \
        labsrv (.10)              labclient (.20)
        UFW + Nginx :443          Nmap / tcpdump / dig
        SSH :22                   SSH from host only
             |
        Daphne 127.0.0.1:8000
             |                 \
        PostgreSQL :5432        Redis :6379
        (loopback)             (loopback)

  Day 4: exported logs -> local SIEM Flask :5000
         -> Vite preview :4173 -> SQLite -> alert / incident
```

### Rules of engagement and trust boundaries

- Scope was the operator-owned Windows host, its two VMs and the private host-only subnet. Network probes targeted the lab server only.
- NAT was connected temporarily for trusted downloads and disconnected for the isolated exercises. The lab client had no default Internet route; a route lookup for 1.1.1.1 returned network unreachable.
- No bridged-network tests, public-target scanning, production credentials, malware or automated infrastructure blocking were required.
- VM snapshots were used for rollback. They are not substitutes for an independent backup; a full Windows backup was not completed.
- Both VMs were powered off for Day 4. SIEM services operated on the Windows host without exposing them to the host-only or physical network.

<!-- pagebreak -->

## 2. Day 1 | Linux administration and infrastructure hardening

**Objective:** Build a reproducible, minimally exposed server baseline before introducing application services.

| Control | Implementation and validation |
|---|---|
| Installation media | Ubuntu Server ISO SHA-256 and signing-key verification performed before installation |
| VM networking | Static server address 192.168.56.10/24; host-only network; DHCP disabled; NAT disconnected during isolated operation |
| Remote administration | Dedicated labadmin account and passphrase-protected SSH key; SSH restricted to the management host |
| SSH hardening | Key-based administration; root login, password authentication and forwarding disabled in the server configuration |
| Host firewall | UFW deny incoming, allow outgoing; management access scoped to 192.168.56.1 |
| Host network boundary | Windows Internet Connection Sharing and forwarding disabled; host-only adapter configured separately from physical network |
| Recovery | Day 1 baseline snapshot created |

After the server booted, service and network state were checked rather than assuming that installation implied security. The management workstation retained access while unnecessary access paths were removed. A boot issue when NAT was connected was handled by starting the VM with NAT disconnected and connecting it temporarily only for approved downloads.

**Acceptance:** Server administrative access and isolated network baseline established. Snapshot: `Day1-Hardened-Baseline`.

**Engineering lesson:** Listening sockets, firewall rules and actual reachability answer different questions. A listening service does not imply that it is reachable from every network origin.

## 3. Day 2 | Application security engineering

**Objective:** Deploy a real Django application with separation of privileges, secure transport and restricted service exposure.

The Football Hub repository was reviewed and dependency remediation performed on a local lab branch. The exercise prioritised known dependency findings and secure deployment over writing a replacement application.

| Component | Lab configuration |
|---|---|
| Application | Dedicated footballhub service account; root-owned application and virtual environment under /opt/football-hub |
| Secrets | Environment file root:footballhub, mode 0640; no secrets exposed in report |
| Web tier | Nginx bound to 192.168.56.10:443; source allowlist; trusted proxy IP header configured |
| Application tier | Daphne loopback 127.0.0.1:8000; systemd-managed service |
| Data tier | PostgreSQL on loopback :5432; dedicated non-superuser app role; Redis on loopback :6379 |
| TLS | Private lab CA; RSA server certificate with IP subject alternative name; protected private-key permissions |

<!-- pagebreak -->

## 3. Day 2 | Validation and dependency handling

### Security remediation

| Item | Before | After / disposition |
|---|---|---|
| Django | 5.2.17 | 5.2.20 |
| Pillow | 12.3 | 13.0; one reported unresolved advisory remained at the checkpoint |
| pip | 24.x | 26.3.1 |
| django-ckeditor | CKEditor 4.22.1 bundled | Unsupported editor warning remained; migration or supported replacement required |

The Day 2 audit checkpoint reported 58 initial advisories reduced to one remaining Pillow advisory with no fixed version identified at the time. This is a historical tool result, not a current advisory assessment; the mitigation and upgrade path must be reassessed before production. CKEditor produced an explicit unsupported-version warning independently of the dependency scan.

### Deployment validation

- Database migrations returned exit code 0; PostgreSQL reported 31 public-schema tables and the vector extension version 0.6.0.
- Django collected 1,424 static files; the static directory was made root-owned and non-writable by group/others.
- Nginx configuration syntax passed; Nginx and the application service reported active.
- The server certificate passed IP verification against the lab CA; a Linux HTTPS request returned HTTP 200 with CA validation.
- Windows curl using Schannel initially failed revocation-status checking. A best-effort revocation option permitted the trusted lab CA connection and returned HTTP 200. The lab had no revocation infrastructure; full revocation validation is not claimed.

| Port | Service | Windows management host |
|---|---|---|
| 22/tcp | SSH | Reachable |
| 443/tcp | HTTPS | Reachable |
| 80/tcp | HTTP | Not reachable |
| 8000/tcp | Daphne | Not reachable |
| 5432/tcp | PostgreSQL | Not reachable |
| 6379/tcp | Redis | Not reachable |

Snapshot: `Day2-Secure-Application-Deployment`.

**Residual risk:** Local CA without certificate revocation, HSTS not enabled for this IP-based lab, and unsupported CKEditor/dependency findings. The deployment was suitable only for the isolated lab; zero security warnings and production readiness were not achieved.

<!-- pagebreak -->

## 4. Day 3 | Networking and infrastructure security

**Objective:** Validate the firewall from a separate minimal client and explain observed traffic at packet level.

A patched Ubuntu client was configured with a static host-only address, a dedicated SSH key, UFW and no default route. Its installed tools included Nmap 7.94SVN, tcpdump 4.99.4 and dig 9.18.39. Wireshark on the Windows workstation was used for offline capture analysis.

### Firewall validation matrix

Tests originated at 192.168.56.20 and targeted 192.168.56.10. The authorised intermediate state temporarily allowed only TCP/443 from the client; Nginx remained a separate application access control.

| Port | Baseline | Temporary HTTPS allowance | Restored baseline |
|---|---|---|---|
| 22 | Filtered | Filtered | Filtered |
| 80 | Filtered | Filtered | Filtered |
| 443 | Filtered | Open | Filtered |
| 5432 | Filtered | Filtered | Filtered |
| 6379 | Filtered | Filtered | Filtered |
| 8000 | Filtered | Filtered | Filtered |

The Nmap TCP connect scan was explicitly limited to these six lab ports. In the baseline capture, client SYN attempts and retries received no response; UFW journal entries independently confirmed blocked traffic. The temporary HTTPS allowance produced SYN-ACK responses. The application still returned HTTP 403 until Nginx was separately authorised; it then returned HTTP 200. The original policy was restored and the final scan showed all six ports filtered.

### Packet-level findings

| Protocol / test | Evidence and conclusion |
|---|---|
| ARP / ICMP | 10 packets (4 ARP, 6 ICMP); 3/3 pings received, 0% loss; mean RTT 2.607 ms |
| TCP | SYN retransmissions in blocked capture; SYN/SYN-ACK/ACK when HTTPS allowed |
| TLS | TLS 1.3; TLS_AES_256_GCM_SHA384; X25519; verification OK |
| DNS | Local resolver 127.0.0.53: A localhost to 127.0.0.1, AAAA to ::1, PTR to localhost; UDP and TCP |
| HTTP | Synthetic loopback plaintext demo on :8080; headers and response body readable |
| HTTPS | TLS handshake visible, application payload unreadable in ordinary Follow TCP Stream |

**Acceptance:** Temporary exceptions removed; final scan verified restoration. Snapshots: `Day3-Firewall-Policy-Validated` and `Day3-Hardened-Network-Client`.

**Interpretation:** ICMP reachability is not TCP authorisation; filtered does not prove a service is absent. DNS exercise covered the local resolver, not external DNS or DNSSEC. Packet size, timing and handshake metadata remain visible under TLS.

<!-- pagebreak -->

## 5. Day 4 | Secure SIEM deployment and supply chain

**Objective:** Turn the authentic Day 3 evidence into a reproducible SOC investigation using SIEM-HUB.

The repository was cloned at commit `0f5977299d83b05f789c209ff8ecf6205d8a6e02` and changes were isolated on `lab/day4-dependency-remediation`. The pinned backend includes Flask, SQLAlchemy, Socket.IO, APScheduler and scikit-learn; the frontend uses React and Vite.

### Dependency remediation and controlled builds

| Audit scope | Initial | Final reported |
|---|---:|---:|
| Backend pinned requirements | 15 | 0 |
| Frontend lockfile | 8 (1 critical, 6 high, 1 moderate) | 0 |
| Installed backend and frontend | Not initially assessed | 0 known vulnerabilities each |

PyJWT was upgraded from 2.13.0 to 2.15.1. The frontend was remediated through a lockfile update without a forced major-version upgrade. The resolved backend inventory and installed-package audit were recorded. pip check reported no broken requirements. Frontend installation with scripts disabled and the production build passed; Recharts deprecation and bundle-size warnings remained.

Flask-APScheduler 1.13.1 and geoip2fast 1.2.2 lacked compatible prebuilt wheels. Rather than relaxing the requirement globally, their source archives were downloaded from PyPI, SHA-256 compared against published values, build configuration inspected, and wheels built in a separate environment. A missing setuptools backend was diagnosed and corrected. The wheelhouse ultimately contained 50 files; source and wheel hash manifests were created. Build, audit and runtime environments remained separate.

### Local security configuration

| Control | Result |
|---|---|
| Service exposure | Flask 127.0.0.1:5000; Vite preview 127.0.0.1:4173 |
| Authentication | Random independent signing secrets; JWT enabled; first registered account administrator |
| Access control | Unauthenticated log upload returned HTTP 401; authenticated rule creation succeeded |
| Runtime safety | Debug disabled; rate limiting enabled; scheduler, ML scoring and auto-retraining disabled |
| Storage | New SQLite investigation database; 18 application tables; stamped migration head f2a7c9e1b5d4 |
| Baseline | No seed/demo data; original logs ingested once |

The isolated investigation used development/preview servers and loopback HTTP, with a non-Secure refresh cookie as an explicit lab-only trade-off. These settings must not be carried into a production deployment or assumed compatible with Docker/CI.

<!-- pagebreak -->

## 6. Day 4 | Detection engineering and incident response

### Case: LAB-D3 repeated blocked connections

**Disposition:** True positive for authorised lab activity, not an adversarial compromise. Medium severity. Incident reference: 8ddaee35 (resolved).

| Time (UTC, 24 Dec 2026) | Evidence | Interpretation |
|---|---|---|
| 14:23:24-25 | 10 UFW block records | Client attempted connections on six distinct ports; policy denied traffic |
| 14:34 | Nmap re-test | TCP/443 became open after temporary UFW authorisation |
| 14:37:25 | Nginx HTTP 403 | Application allowlist remained effective |
| 14:51:07 | Nginx HTTP 200 | Authorised HTTPS access following Nginx policy change |
| Later | Final Nmap re-test | Original firewall policy restored; six ports filtered |
| 23:31:07 | Rule creation | Authenticated admin created the threshold rule |
| 23:33:43 | Alert creation | Historical evaluation generated one alert and a new incident |
| 23:39:08 | Investigation note | Findings and authorised disposition recorded; incident later resolved |

### Event normalisation and threshold logic

10 of 10 UFW lines parsed successfully; 2 Nginx events were visible in the UI. Read-only database inspection confirmed 12 events and preserved fields: event type, category, source type, source IP, destination IP, source/destination ports, hostname, outcome, timestamp, parsed protocol and raw message.

| Rule attribute | Value |
|---|---|
| Name / type | LAB-D3 repeated blocked connections / threshold |
| Filters | event_type=connection_blocked; category=network |
| Threshold and grouping | At least 5 matching events in 60 seconds, grouped by source_ip |
| Evaluation time | 24 December 2026 14:23:25 UTC |
| Observed | 10 events from 192.168.56.20 to 192.168.56.10 |
| Distinct destination ports | 22, 80, 443, 5432, 6379, 8000 (separately verified) |

The engine normally looks back from the current UTC time. Historical evaluation used a process-local mocked detection clock, with guards verifying the scoped dataset and no matching future events. The Windows system time and original event timestamps were unchanged. The alert was created at investigation time, not at the historical event time.

### SOC triage and closeout

The threshold generated one alert and enrichment created one new incident (correlation score zero, reason: new incident). Investigation notes documented the firewall and Nginx policy changes, corroborating Nmap and packet captures, the authorised activity and the decision that no further containment was required. The incident was assigned and resolved; the dashboard displayed zero open alerts and zero active incidents. Final duplicate-prevention, database integrity and shutdown checks were reported passed by the operator.

<!-- pagebreak -->

## 7. Engineering judgement, limitations and next steps

### Findings and remediation backlog

| Priority | Finding / limitation | Recommended next action |
|---|---|---|
| High before production | Football Hub: unsupported CKEditor 4 and reported remaining Pillow advisory | Replace editor or adopt supported licensed option; reassess current advisories, exposure and regression tests |
| High before production | Local CA lacks revocation; SIEM loopback HTTP and development servers | Production TLS, maintained deployment stack, secure refresh cookies, certificate lifecycle and revocation |
| High before production | No verified full host backup or disaster-recovery restoration | Independent backups; test restore; verify OS patch/support status |
| Medium | Historical engine only has a lower time bound; lab used a guarded test clock | Add explicit bounded as-of evaluation, preserve event time, deterministic alert deduplication and time-window tests |
| Medium | Threshold counts events, not distinct destination ports | Add distinct-port aggregation; test same-port repeats, window boundaries, source grouping and duplicate suppression |
| Medium | One incident created, not multi-alert correlation validation | Test deterministic grouping of related/unrelated alerts and incident lifecycle |
| Medium | No production ML validation or representative baseline | Use sufficiently diverse labelled or representative data; measure false positives and drift before deployment |
| Medium | GeoIP data and source packages only received limited build review | Establish dependency provenance, locked transitive versions, hashes/SBOM, review bundled data and build isolation |
| Medium | Partial role and auth validation only | Run full RBAC, session lifecycle, negative auth, input validation and integration test suites |
| Low | Frontend deprecation and bundle-size warnings | Plan Recharts migration and code splitting; assess CI/Docker impact of loopback-only preview changes |

### Claim boundaries

- No external attacker or compromise was demonstrated. All activity was authorised and restricted to the lab.
- Zero reported vulnerabilities is an audit snapshot, not an absence-of-vulnerabilities guarantee. The initial and final counts apply to specific tools, versions and scopes.
- The observed alert detected repeated blocked connections. The separate six-port evidence supports scanning behaviour; the rule does not implement a distinct-port scan detector.
- No MITRE ATT&CK mapping or IOC matches were configured for the incident. No threat-intelligence accuracy, multi-alert correlation, ML model performance or automatic response was validated.
- Syslog lacked an explicit year/timezone. The stored date/time matched the lab's UTC clock for this exercise; general timezone and rollover handling remain untested.
- Snapshots are rollback aids, not backups; the lab did not prove host resilience, full log collection completeness or production readiness.

**Final recommendation:** GO for the completed controlled lab and portfolio demonstration. NO-GO for direct production deployment without the above remediation, testing and operational controls.

<!-- pagebreak -->

## 8. Evidence index and reproducibility

Evidence is retained locally under the operator's lab-evidence directory; this report contains only non-sensitive summaries. Files below are named from the exercise. If an item is not already collected, obtain it before citing it as a public artefact.

| Evidence (relative to lab-evidence) | What it supports |
|---|---|
| day3-client/day3-arp-icmp.pcap | ARP and ICMP baseline |
| day3-client/day3-tcp-blocked.pcap | Baseline TCP SYN attempts and retransmissions |
| day3-client/day3-tcp-allowed.pcap | Temporary HTTPS allowance and handshake |
| day3-client/day3-https-200.pcap | TLS-protected application request |
| day3-client/day3-dns.pcap | Local UDP/TCP DNS query and response |
| day3-client/day3-http-plaintext.pcap | Synthetic plaintext HTTP demonstration |
| day3-client/day3-nmap-baseline.txt | Six-port filtered baseline |
| day3-client/day3-nmap-authorized.txt | HTTPS-only temporary access |
| day3-server/day3-ufw-client-blocks.txt | Ten original firewall block lines |
| day3-server/day3-nginx-client-access.txt | Original HTTP 403 and 200 access lines |
| day4/siem-backend-audit-initial.txt; siem-backend-audit-remediated.txt | Before/after direct dependency results |
| day4/siem-frontend-audit-remediated.txt; siem-frontend-audit-installed.txt | Frontend audit results (installed audit also evidenced by npm output) |
| day4/siem-source-sha256.csv; siem-wheelhouse-sha256.csv | Source and wheel integrity records |
| day4/siem-backend-installed.txt; siem-backend-audit-installed.txt | Installed version inventory and full dependency scan |
| day4/siem-historical-detection.txt | Guarded evaluation, 10 events, six ports, one alert |
| day4/siem-duplicate-alert-test.txt; siem-final-state.txt | Operator reported final checks passed; review exact stored outputs locally |

Final restored Nmap scan, firewall rules, certificate verification, packet views and SIEM incident status were also evidenced by screenshots. The final Nmap text export and full hash-comparison output were not independently reviewed. Ignore accidental zero-byte hash-manifest duplicates.

### Reproducibility and GitHub publication

Suggested repository layout: README.md (this report); evidence/ (sanitised excerpts only); diagrams/ (topology); screenshots/ (redacted views); docs/ (private operational notes kept outside the public repository).

Keep original evidence, database, wheelhouse and backups local. Check SHA-256 against recorded manifests before sharing copies. Redact emails, usernames/IDs where unnecessary, credentials, JWTs, cookies, private keys, environment files and unrelated packet payloads. Do not publish raw captures automatically. Document the exact commit and remediation diff; the report does not claim a commit or push occurred.

<!-- pagebreak -->

## 9. Technical interview briefing

### 60-second project explanation

I built an isolated two-VM cybersecurity lab on a resource-constrained Windows workstation and reused two applications I developed: Football Hub and SIEM-HUB. I hardened Linux administration and network boundaries, deployed Django behind Nginx with TLS and loopback-only internal services, and proved the firewall policy from a second client using Nmap, tcpdump and Wireshark. I then imported 12 genuine firewall and web events into my SIEM, configured a five-event threshold, and used a controlled historical evaluation to produce a medium-severity alert and incident. I documented the investigation, restored the original policy and resolved the incident. The project demonstrates defensive engineering and evidence-based validation, with clear limits on what was tested.

### Interview questions and talking points

| Question | Answer to develop |
|---|---|
| Why isolate internal services if a firewall already exists? | Defence in depth: loopback binding reduces reachable attack surface independently of packet filtering. UFW controls ingress; Nginx separately controls application access. |
| How did you prove the firewall worked? | Compare baseline and temporary-allowance Nmap states with socket listeners, UFW logs and SYN/SYN-ACK packet evidence; restore the original policy and repeat the scan. |
| How did you handle source-only Python packages? | Inspect exact pinned source archives, compare published SHA-256, review build configuration, build in a separate environment, install offline from a wheelhouse and audit resolved dependencies. |
| Why did you use a historical test clock? | Logs were hours old and the engine used a rolling window from current UTC. The guarded evaluation preserved evidence; production should support an explicit bounded as-of parameter. |
| Does your rule detect port scanning? | It detects repeated blocked connections; six distinct destination ports and Nmap evidence substantiate this specific scan. A distinct-port rule requires separate implementation and tests. |
| What proves incident response? | Alert creation, one new incident, assignment, investigation note, authorised disposition and resolution. No real containment or multi-alert correlation was tested. |
| What would you improve first? | Remove unsupported dependencies/editor, formalise historical evaluation and rule tests, verify backup/restore, run broader RBAC and regression tests, deploy with production TLS and serving infrastructure. |

### CV-ready achievement

- Built and hardened an isolated Ubuntu/VirtualBox cybersecurity lab; validated network isolation and firewall controls using Nmap, Wireshark and packet captures.
- Remediated 23 reported SIEM dependency findings and implemented an offline Python wheelhouse with verified source builds and installed-package auditing.
- Ingested 12 genuine lab events, configured a threshold detection rule and investigated and resolved an automatically created security incident while preserving evidence timestamps.

**Interview evidence to show:** topology, the baseline vs restored/authorised Nmap comparison, plaintext vs TLS capture, before/after dependency audit, one alert and resolved incident. Explain the observed limitations instead of claiming an enterprise production deployment or a real attack.

---

*Report prepared from the operator's four-day lab transcripts and screenshots; completion reported by the operator on 24 December 2026. Publication-ready narrative; verify and redact evidence files before sharing.*

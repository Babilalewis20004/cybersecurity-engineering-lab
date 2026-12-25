# Cybersecurity Lab: Secure Infrastructure to Incident Response

A four-day home lab, completed on 24 December 2026. I built and hardened two Ubuntu virtual machines, deployed a Django application behind a restricted HTTPS proxy, tested the firewall at packet level, then used the resulting logs to detect, investigate and resolve an incident in my own SIEM.

All testing was authorised and limited to machines I own on an isolated network.

## Results

| Area | Outcome |
|---|---|
| Infrastructure | Two hardened Ubuntu Server VMs on a private host-only network |
| Exposure | Only SSH and HTTPS reachable from the management host; application server, database and cache not reachable remotely |
| Firewall | Six ports tested before, during and after a temporary HTTPS rule; original policy restored |
| Dependencies | SIEM-HUB: 23 reported vulnerabilities reduced to 0. Football Hub: 58 advisories reduced to 1 with no fix available at the time |
| Detection and response | 12 real log events ingested, 1 alert raised, 1 incident investigated and resolved |

The lab reuses two applications I had already built: [Football Hub](https://github.com/Babilalewis20004/football-hub-django) as the target application and [SIEM-HUB](https://github.com/Babilalewis20004/SIEM-HUB) as the monitoring layer. This repository covers their deployment and testing in the lab, not their original development.

## Architecture

```text
        Windows management workstation
        192.168.56.1 | SIEM-HUB on 127.0.0.1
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
        (loopback)              (loopback)
```

| Component | Configuration |
|---|---|
| Host | Windows 10, Intel Core i5-3320M, 16 GB RAM |
| Hypervisor | VirtualBox 7.2.24, host-only network, DHCP disabled |
| VMs | Ubuntu Server 24.04.5 LTS, static addresses |

The hardware was limited, so I ran native services instead of a full container stack. NAT was connected only for trusted downloads and disconnected during the isolated tests.

## Day 1: Server hardening

- Verified the Ubuntu ISO checksum and signing key before installation.
- Set up key-based SSH from the management host only, with root login, password authentication and forwarding disabled.
- Configured UFW to deny incoming traffic by default.
- Took a snapshot of the hardened baseline for rollback.

## Day 2: Application deployment

- Ran Football Hub under a dedicated service account, with the code owned by root and secrets in a restricted environment file.
- Bound Daphne, PostgreSQL and Redis to loopback, and used a non-superuser database role.
- Placed Nginx in front with a source allowlist and a TLS certificate from a private lab CA.
- Upgraded vulnerable dependencies, including Django 5.2.17 to 5.2.20.

Reachability from the management host:

| Port | Service | Result |
|---|---|---|
| 22 | SSH | Reachable |
| 443 | HTTPS | Reachable |
| 80 | HTTP | Not reachable |
| 8000 | Daphne | Not reachable |
| 5432 | PostgreSQL | Not reachable |
| 6379 | Redis | Not reachable |

## Day 3: Firewall and packet analysis

I scanned the server from the second VM with an Nmap TCP connect scan limited to six ports. I then allowed HTTPS temporarily, scanned again, restored the original policy and ran a final scan.

| Port | Baseline | HTTPS temporarily allowed | Restored |
|---|---|---|---|
| 22 | Filtered | Filtered | Filtered |
| 80 | Filtered | Filtered | Filtered |
| 443 | Filtered | **Open** | Filtered |
| 5432 | Filtered | Filtered | Filtered |
| 6379 | Filtered | Filtered | Filtered |
| 8000 | Filtered | Filtered | Filtered |

What the logs and captures showed:

- **Blocked traffic:** Wireshark showed SYN packets and retries with no response, and the UFW journal recorded the matching blocks.
- **Allowed traffic:** the full SYN, SYN-ACK, ACK handshake completed once HTTPS was allowed.
- **Defence in depth:** opening the firewall was not enough. Nginx still returned HTTP 403 until I authorised the client there too, and then returned HTTP 200.
- **Encryption:** the connection used TLS 1.3. The handshake was visible but the application data was not, unlike a plaintext HTTP demo I captured for comparison.

## Day 4: Detection and incident response

I deployed SIEM-HUB on loopback only and imported the real Day 3 logs: 10 firewall blocks and 2 Nginx access records.

**Supply chain**

- Reduced reported vulnerabilities from 15 to 0 in the backend and from 8 to 0 in the frontend.
- Installed Python packages offline from a local set of 50 wheels. Two had no compatible prebuilt wheel, so I checked the source archives against their published SHA-256 values and built them in a separate environment.

**Detection rule:** at least 5 blocked connections from one source IP within 60 seconds.

**Timeline (UTC, 24 December 2026)**

| Time | Event |
|---|---|
| 14:23 | 10 connections from the client blocked across six ports |
| 14:34 | HTTPS allowed temporarily and confirmed open with Nmap |
| 14:37 | Nginx refuses the client with HTTP 403 |
| 14:51 | Client authorised in Nginx, HTTP 200 returned |
| Later | Original policy restored and confirmed by a final scan |
| 23:31 | Detection rule created in SIEM-HUB |
| 23:33 | Alert raised and incident created |
| 23:39 | Investigation notes recorded; incident then resolved |

**Outcome:** a true positive for authorised lab activity, medium severity. The firewall logs, Nmap results and packet captures all agreed, and no containment was needed.

The logs were several hours old by the time I imported them, and the engine only looks back from the current time. I ran the rule against a controlled test clock and left the original event timestamps unchanged.

## Limitations

- This is an isolated lab, not a production deployment, and there was no real attacker.
- The rule counts blocked connections. It does not count distinct ports, so it is not a dedicated port-scan detector.
- Zero reported vulnerabilities reflects the tools and versions used on the day, not a guarantee.
- Football Hub still uses CKEditor 4, which is unsupported, and had one open Pillow advisory.
- The private CA has no certificate revocation, and SIEM-HUB ran on development servers over loopback HTTP.
- VM snapshots are for rollback and do not replace backups.
- Machine learning detection, multi-alert correlation and automated response were not tested.

## Next steps

1. Replace CKEditor 4 and reassess the open Pillow advisory.
2. Add a distinct-port rule so SIEM-HUB can detect port scans directly.
3. Support historical log evaluation in SIEM-HUB without a test clock.
4. Set up independent backups and test a restore.
5. Extend testing of access control and session handling.

## Evidence

The findings are based on Nmap output, UFW and Nginx logs, packet captures, dependency audits and SIEM-HUB screenshots. Raw captures and logs are kept out of this repository because they contain environment details.

## Tools

Ubuntu Server, VirtualBox, UFW, OpenSSH, Nginx, Django, Daphne, PostgreSQL, Redis, Nmap, Wireshark, tcpdump, dig, pip-audit, npm audit, SIEM-HUB

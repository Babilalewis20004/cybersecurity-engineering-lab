# Cybersecurity Lab — Visual Evidence

**23–24 December 2026 | Controlled, authorised lab | Windows host, Ubuntu VMs, VirtualBox**

This evidence documents an end-to-end security workflow: isolated infrastructure, service hardening, network-control validation, packet analysis, log ingestion, rule-based detection and incident investigation. All tests were conducted against the private lab network (`192.168.56.0/24`), not external systems.

## Key findings

- The client (`192.168.56.20`) scanned the lab server (`192.168.56.10`) on six TCP ports. All six were filtered at baseline and again following policy restoration.
- During a temporary, authorised rule change, only HTTPS (443/TCP) was reachable. Nginx initially rejected the request with HTTP 403; subsequent logs recorded HTTP 200 after the temporary application access policy change.
- Wireshark captures distinguish unanswered SYN attempts from successful TCP responses and show the difference between readable synthetic HTTP traffic and encrypted TLS 1.3 application data.
- SIEM-HUB imported ten UFW block records and two Nginx access records (12 events total). A historical threshold rule (five events per source IP within 60 seconds) generated one medium-severity alert from ten matching events. The linked incident was investigated, classified as authorised lab activity and resolved.

## Selected highlights

### 1. Network access policy: baseline and authorised HTTPS

All six selected TCP ports were filtered in the baseline test.

![Baseline Nmap output: all six TCP ports filtered](screenshots/04-day3-nmap-baseline.png)

Temporary authorisation exposed only TCP 443 to the lab client; HTTP 403 demonstrates that transport-layer reachability and application-layer access control are distinct.

![Authorised Nmap output: HTTPS open and five ports filtered, followed by HTTP 403](screenshots/05-day3-nmap-authorized-https.png)

### 2. Packet-level validation

Repeated SYN requests and retransmissions in the blocked capture are consistent with the firewall dropping traffic. The filter displays initial SYN packets, so the screenshot alone does not establish absence of replies.

![Wireshark blocked TCP SYN attempts and retransmissions](screenshots/06-day3-wireshark-blocked-tcp.png)

Server-to-client SYN-ACK responses on port 443 confirm the permitted TCP response.

![Wireshark allowed TCP SYN-ACK packets](screenshots/07-day3-wireshark-allowed-tcp.png)

### 3. SIEM ingestion and detection

The normalised records include firewall blocks and both failed and successful Nginx requests.

![SIEM log explorer showing firewall and Nginx events](screenshots/15-day4-siem-normalized-events.png)

The historical threshold evaluation generated one medium-severity rule alert for ten matching firewall events from a single source.

![SIEM threshold alert](screenshots/16-day4-siem-threshold-alert.png)

### 4. Investigation and closure

The incident was resolved after confirming the activity was an authorised lab test. The assigned account has been redacted for public sharing.

![Resolved incident](screenshots/17-day4-siem-incident-resolved.png)

## Complete screenshot index

| File | Evidence and interpretation |
| --- | --- |
| [01 — Hardened baseline snapshot](screenshots/01-day1-hardened-snapshot.png) | VirtualBox snapshot creation and listing for the Day 1 baseline. Snapshot description records Ubuntu, isolated networking, UFW and hardened SSH; this is a checkpoint record, not proof of every individual configuration setting. Local snapshot identifiers redacted. |
| [02 — Backend service listeners](screenshots/02-day2-backend-loopback-listeners.png) | PostgreSQL listens on IPv4 loopback (5432), Redis on loopback (6379) and Redis responds to PING. SSH also listens on wildcard addresses; the firewall controls remote access. Captured during service setup, not after final web deployment. |
| [03 — Isolated client network](screenshots/03-day3-isolated-client-network.png) | Client static addressing on `192.168.56.20/24`, only a connected IPv4 route and no route to an external test address at the time of capture. |
| [04 — Nmap baseline](screenshots/04-day3-nmap-baseline.png) | Ports 22, 80, 443, 5432, 6379 and 8000 filtered from the client; no responses. |
| [05 — Nmap authorised HTTPS](screenshots/05-day3-nmap-authorized-https.png) | Only HTTPS becomes open; Nginx initially returns HTTP 403. |
| [06 — Wireshark blocked TCP](screenshots/06-day3-wireshark-blocked-tcp.png) | Client SYN requests and retransmissions across the six selected ports. Compare with the Nmap baseline and server UFW events. |
| [07 — Wireshark allowed TCP](screenshots/07-day3-wireshark-allowed-tcp.png) | SYN-ACK packets from server port 443. A complete handshake is supported by the accompanying capture analysis, but this display filter shows only SYN-ACKs. |
| [08 — Local DNS](screenshots/08-day3-wireshark-dns.png) | Loopback DNS A, AAAA and PTR requests/responses involving the local stub resolver. Not evidence of external DNS reachability. |
| [09 — HTTP plaintext](screenshots/09-day3-wireshark-http-plaintext.png) | Follow TCP Stream displays a synthetic loopback HTTP request, response and readable body. No real user data used. |
| [10 — TLS handshake](screenshots/10-day3-wireshark-tls-handshake.png) | TLS 1.3 Client Hello and Server Hello traffic between lab client and server. |
| [11 — TLS encrypted stream](screenshots/11-day3-wireshark-tls-encrypted-stream.png) | Follow TCP Stream displays encrypted records rather than readable HTTP content; some handshake metadata remains visible. |
| [12 — TLS verification](screenshots/12-day3-tls-verification.png) | OpenSSL establishes TLS 1.3 and reports certificate verification OK, with the server certificate CN visible. This does not independently establish all hostname/IP matching or revocation properties. |
| [13 — Restored control and snapshots](screenshots/13-day3-firewall-restored.png) | Final scan shows all six selected ports filtered again; VirtualBox displays the validated server and client snapshots. |
| [14 — Firewall ingestion](screenshots/14-day4-siem-firewall-ingestion.png) | 10 of 10 UFW lines ingested, zero reported parse failures. |
| [15 — Normalised events](screenshots/15-day4-siem-normalized-events.png) | Events classified by type, category, source, IP, severity and outcome; Nginx failure/success alongside firewall blocks. |
| [16 — Threshold alert](screenshots/16-day4-siem-threshold-alert.png) | One open medium alert: ten matching events from the lab client within the configured 60-second window (threshold five). |
| [17 — Incident resolved](screenshots/17-day4-siem-incident-resolved.png) | Linked incident status resolved; assigned account redacted. |
| [18 — Final dashboard](screenshots/18-day4-siem-final-dashboard.png) | Zero active incidents and open alerts. Detection is disabled intentionally for this historical evaluation; this does not demonstrate production live monitoring. |
| [19 — Investigation notes](screenshots/19-day4-siem-investigation-notes.png) | Analyst's recorded finding, disposition and response: true-positive rule detection of authorised lab activity; no unauthorised access observed within the exercise scope. Note author identifier redacted. |

## Scope and evidence handling

- Images are PNG exports of genuine lab screenshots. Some were cropped to focus on relevant evidence and to exclude personal/account information; opaque redactions cover local identifiers and the assigned account. No security results were simulated or visually reconstructed.
- Private lab IPs and virtual-network protocol details are retained for technical context.
- The rule was evaluated against a historical time window; automatic scheduling and machine-learning scoring were disabled. The evidence does not claim ML detection, live SOC monitoring, successful intrusion, or production readiness.
- The report and original evidence logs/PCAPs provide additional context. These screenshots are a portfolio selection, not a substitute for original forensic evidence.
- `SHA256SUMS.txt` records the hashes of the **sanitised PNG exports**, not the original packet captures or their original hashes.

## GitHub upload

Extract the archive into a local repository directory such as `docs/evidence/`, preserving the `screenshots/` folder beside this README. Commit the individual PNG files, this README and the checksum manifest rather than committing only the ZIP. From the main project README, link to `docs/evidence/README.md` and optionally embed selected highlights using relative paths. Keep original PCAPs, databases, credentials and logs with sensitive content private unless separately reviewed and sanitised.

Related project: [SIEM-HUB](https://github.com/Babilalewis20004/SIEM-HUB).

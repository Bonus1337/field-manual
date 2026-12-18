---
id: osint-2026-darknet-cti
title: "Cybercrime and the darknet - from threat observation to CTI reporting"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "darknet",
    "dark-web",
    "deep-web",
    "surface-web",
    "tor",
    "onion-routing",
    "onion-services",
    "ed25519",
    "base32",
    "sha3-256",
    "socks5",
    "dns",
    "https",
    "vpn",
    "i2p",
    "hyphanet",
    "opsec",
    "fingerprinting",
    "virtualization",
    "tails",
    "whonix",
    "qubes-os",
    "snapshots",
    "network-isolation",
    "phishing",
    "onion-location",
    "openpgp",
    "gnupg",
    "gpg4win",
    "keepassxc",
    "key-fingerprint",
    "digital-signatures",
    "digital-evidence",
    "chain-of-custody",
    "sha256",
    "utc",
    "cti",
    "threat-intelligence",
    "ransomware",
    "infostealer",
    "initial-access",
    "raas",
    "maas",
    "data-breach",
    "credential-exposure",
    "combo-list",
    "data-minimization",
    "admiralty-code",
    "tlp",
    "attribution",
    "correlation",
    "confirmation-bias",
    "verification",
    "ioc",
    "soc",
    "csirt",
    "incident-response",
    "cert-polska",
    "gdpr",
    "python",
    "have-i-been-pwned",
    "ransomware-live",
    "threat-monitoring",
  ]
difficulty: intermediate
shortDescription: "Technical foundations of Tor, safe analysis of cybercrime intelligence, evidence verification, correlation and organizational threat reporting."
updatedAt: "2026-12-18"
---

# Cybercrime and the darknet - from threat observation to CTI reporting

## Why I write this note

Imagine a SOC team receiving information about the alleged sale of access to an organization's infrastructure. The listing contains the company's name, a claimed compromise date and a description of the data. Does this mean we have a confirmed incident? No. Can we ignore the information? No, either.

The space between dismissing a signal and prematurely announcing a breach is precisely where a Cyber Threat Intelligence (CTI) analyst works. I am not interested in merely finding a sensational post. I want to establish its relevance to the organization and communicate my findings to people who can reduce the risk.

The darknet is one source of intelligence alongside security telemetry, CERT advisories, public reports and information from organizational systems. It is not a magical place where every statement is true. Impersonation, scams, repeatedly resold historical data and deliberate reputation manipulation are all part of this ecosystem.

## Mindset

### Observation is not participation

My research question defines the scope: is there a credible threat signal concerning a particular organization? I do not need to purchase data, contact a seller, authenticate using exposed credentials or download entire personal data collections to produce a useful report.

I distinguish four layers:

| Layer        | Example                                                                    |
| ------------ | -------------------------------------------------------------------------- |
| Observation  | A post containing the company's name was visible at a specific time        |
| Claim        | The author claims to possess VPN access                                    |
| Hypothesis   | The organization may have lost control of credentials                      |
| Confirmation | The system owner established unauthorized activity using its own telemetry |

Each layer carries a different evidential weight. I do not replace the word "claims" with "proven" merely because the information appeared in several aggregators. They may all reproduce the same source.

### Surface web, deep web, darknet and dark web

| Term        | Meaning                                          | Example                                           |
| ----------- | ------------------------------------------------ | ------------------------------------------------- |
| Surface web | Publicly accessible, searchable part of the web  | Company website                                   |
| Deep web    | Resources not indexed by ordinary search engines | Email, intranets, documents behind authentication |
| Darknet     | Overlay network requiring specialized software   | Tor, I2P                                          |
| Dark web    | Web services operating within darknets           | Onion websites                                    |

Lack of indexing does not imply illegality. Tor can support privacy, access to news and whistleblower communications. Conversely, cybercrime is not confined to the darknet: relevant information also appears on ordinary websites and messaging platforms.

## Recon - technical foundations of Tor

### Onion routing

Tor originated in research into communication privacy. Its network uses relays and layered encryption to limit what an individual participant knows about the entire connection.

```mermaid
flowchart LR
    A[Tor client] --> B[Guard]
    B --> C[Middle]
    C --> D[Exit]
    D --> E[Public HTTPS website]
```

In a typical connection to the public Internet, the guard knows the client's address but not the destination service. The middle relay knows adjacent nodes in the circuit. The exit connects to the destination but does not directly receive the client's address. The service sees the exit address.

Tor's layered encryption does not replace TLS. HTTPS, when used correctly, protects content between the exit and the public website. An observer with visibility into several points in the network may attempt traffic correlation. Tor does not guarantee anonymity against every adversary.

### SOCKS versus VPN

Tor provides applications with a SOCKS proxy. It transports TCP streams rather than arbitrary IP packets. Typical local ports are 9050 for the Tor service and 9150 for Tor Browser, depending on configuration.

| Mechanism       | Limitation                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------------ |
| SOCKS           | Applications must use the proxy; other processes may connect directly                            |
| Name resolution | A local resolver may expose DNS queries if the application does not pass names through the proxy |
| UDP and ICMP    | These are not ordinary streams supported by Tor                                                  |
| VPN             | Shifts trust to the VPN operator without eliminating application-level identification            |
| HTTPS           | Protects connection content without concealing all metadata                                      |

The threat model matters more to an analyst than the number of intermediary layers. Signing into a personal account, opening a malicious document or misconfiguring an application can undermine transport-level privacy protections.

### Onion services

For an onion service, the client and server establish circuits within Tor. Introduction points help establish the connection, while a rendezvous point enables communication without an ordinary exit relay. In a typical architecture, both parties use their own circuits.

A v3 onion address contains encoded data associated with the service's public key. It is not a domain name assigned by a conventional DNS registrar.

| Component          |                        Size |
| ------------------ | --------------------------: |
| Ed25519 public key |                    32 bytes |
| Checksum           |                     2 bytes |
| Version (0x03)     |                      1 byte |
| Total              |                    35 bytes |
| Base32 encoding    | 56 characters before .onion |

The checksum is the first two bytes of SHA3-256 calculated over the string `.onion checksum`, the public key and the version byte. V2 addresses had 16 characters and are no longer supported by modern Tor.

### Local onion address validation

Checking the format and checksum requires no network connection. The following script does not visit any website. It also handles invalid characters instead of terminating with an exception.

```python
import base64
import binascii
import hashlib
import hmac
import re


def onion_ok(address: str) -> bool:
    label = address.strip().lower().removesuffix(".onion")
    if not re.fullmatch(r"[a-z2-7]{56}", label):
        return False
    try:
        raw = base64.b32decode(label.upper())
    except (ValueError, binascii.Error):
        return False
    key, checksum, version = raw[:32], raw[32:34], raw[34:]
    expected = hashlib.sha3_256(
        b".onion checksum" + key + version
    ).digest()[:2]
    return version == b"\x03" and hmac.compare_digest(checksum, expected)


# Synthetic test vector, not an operational onion service.
key = bytes(range(32))
version = b"\x03"
checksum = hashlib.sha3_256(b".onion checksum" + key + version).digest()[:2]
label = base64.b32encode(key + checksum + version).decode().lower()
address = label + ".onion"
assert onion_ok(address)
assert not onion_ok("!" + address[1:])
assert not onion_ok("a" * 16 + ".onion")
assert not onion_ok(base64.b32encode(key + bytes([checksum[0] ^ 1, checksum[1]]) + version).decode())
print("4 validation tests: OK")
```

A valid checksum confirms identifier structure, not reputation, availability or the owner's identity. A clone can also have a perfectly valid v3 address. Furthermore, a two-byte checksum is not proof of authenticity.

I verify the address of a legitimate public service with its owner: on its official HTTPS website, through the `Onion-Location` header or an authentic signed announcement. I compare every character rather than just the beginning and end.

```bash
# Public Tor Project website; read HTTP headers only.
curl -sI https://www.torproject.org | grep -i '^onion-location:'
```

The absence of this header is not evidence of fraud. An organization may publish its address through another method.

### Alternative networks

I2P uses mechanisms known as garlic routing and focuses primarily on communication within its own network. Hyphanet, formerly Freenet, focuses on distributed content storage. Hornet is an example of an academic anonymous communication architecture rather than an equivalent ready-to-use Tor research environment.

I do not assume that tools or service identification mechanisms from one network automatically work in another.

## OPSEC - research environment

### Isolation instead of promises of anonymity

| Solution    | Characteristics                                                          | Limitation                                             |
| ----------- | ------------------------------------------------------------------------ | ------------------------------------------------------ |
| Tor Browser | Browser with fingerprinting mitigations and website isolation mechanisms | Does not automatically isolate the entire host         |
| Tails       | Amnesic live operating system with optional encrypted persistent storage | Does not eliminate user errors or hardware-level risks |
| Whonix      | Separation between Workstation and Gateway                               | Requires correctly configured virtualization           |
| Qubes OS    | Compartmentalization of working environments                             | Requires compatible hardware and administrative skills |

In the lab, I separate the host, analysis environment and evidence store. I keep software updated, avoid sharing sensitive host directories and do not open unknown files. A snapshot helps restore the environment, but it does not replace evidence backups or undo a potential information disclosure.

Tor Browser offers Standard, Safer and Safest security levels. Safest disables JavaScript on all websites by default, while Safer restricts it on websites without HTTPS, among other protections. Greater restrictions may impair website functionality. I do not install arbitrary extensions or treat private browsing as complete isolation.

Tor bridges and transports such as obfs4, Snowflake and WebTunnel are mechanisms for countering network access restrictions. They do not guarantee undetectability and are not substitutes for organizational security controls. VPN use does not eliminate identification risks either, and introduces another party that must be trusted.

### OpenPGP, signatures and key continuity

OpenPGP enables data encryption and digital signature verification. GnuPG is one implementation of this standard. Gpg4win, GPG Suite and Seahorse provide different interfaces for working with keys.

In CTI analysis, I am particularly interested in the key fingerprint and signature validity, not an arbitrary user name in a certificate. Two identical public keys published in different places may simply be copies. Independently issued messages correctly signed with the same key provide stronger evidence of control over that key, but still do not establish the identity of a particular person.

Here is an example of verifying the signature of a legitimate software package after independently verifying the publisher's key and fingerprint:

```bash
gpg --import publisher-public.asc
gpg --fingerprint
gpg --verify release.sig release.tar.gz
```

A successful signature verification establishes consistency between the signature, data and key. It does not automatically establish that the key belongs to the claimed publisher. I do not certify third-party keys or publish such certifications without justification.

KeePassXC can protect organizational secrets and key-related information. GnuPG, not the password manager, performs signing operations. Private key backups and revocation certificates require a dedicated access, encryption and backup policy.

## Recon - the cybercrime ecosystem

### Intelligence sources

| Category                            | Value to the analyst                              | Interpretation risk                           |
| ----------------------------------- | ------------------------------------------------- | --------------------------------------------- |
| Forums                              | Observations about trends and threat actor claims | Impersonation, outdated information           |
| Criminal marketplaces               | Information about types of advertised assets      | Scams, recycled data                          |
| Ransomware leak sites               | Claims about victims                              | Pressure on victims, false attribution        |
| Messaging platforms                 | Information about campaigns and changes           | Reposted statements, fake channels            |
| Pastebins and file-sharing services | Signals of information publication                | Missing context and provenance                |
| Infostealer logs                    | Signals of credential exposure                    | Sensitive data, potential unauthorized access |

For organizational monitoring, I primarily use authorized and public defensive sources: CERT advisories, CTI vendor reports, aggregators of claimed ransomware victims and exposure checks for my own organization's domain through Have I Been Pwned after verifying authorization.

The ransomware.live aggregator collects information about claimed victims. An entry in such an aggregator is not independent confirmation of a compromise. If three sources repeat one group's statement, I have one original claim and three distribution paths.

Onion search engines and crawlers have incomplete indexes, and their results may include dangerous or illegal content. Indiscriminate automated collection conflicts with data minimization. In this workflow, I use reports, metadata and controlled educational datasets rather than directly exploring criminal marketplaces.

### Analyst's glossary

| Term           | Meaning for CTI                                                              |
| -------------- | ---------------------------------------------------------------------------- |
| Combo list     | Collection of username-password pairs, often from multiple previous breaches |
| Fullz          | A collection of personal and financial information                           |
| Logs           | Data stolen by infostealers, such as credentials and session tokens          |
| Initial access | A claim of possessing access to organizational infrastructure                |
| Dump / DB      | Database export                                                              |
| Escrow         | Intermediary arrangement for settling a transaction                          |
| Vouch          | Endorsement of an account's reputation by other users                        |
| RaaS           | Ransomware as a Service                                                      |
| MaaS           | Malware as a Service                                                         |
| Exit scam      | An operator disappears with entrusted funds                                  |
| Exclusive      | Claimed exclusivity that cannot be taken at face value                       |

This glossary supports risk classification, not the assessment of purchase opportunities. For example, information about infostealer logs points to possible device and session compromise, whereas an old database dump may require a different response scope.

## Analysis - from claim to hypothesis

### Anatomy of a listing

In a report, I distinguish the named entity, claimed asset type, publication date, claimed acquisition date and available metadata. I do not assume the asset description is accurate.

| Question                               | Why it matters                                                |
| -------------------------------------- | ------------------------------------------------------------- |
| Who is named in the post?              | The name may belong to a different entity or supplier         |
| What asset is claimed?                 | Different kinds of data require different protective measures |
| When was the post published?           | Allows reconstruction of the timeline                         |
| How old is the information?            | Helps distinguish a new incident from recycled data           |
| What has been independently confirmed? | Separates evidence from threat actor marketing                |
| What remains unknown?                  | Helps plan SOC verification activities                        |

Account reputation is merely a characteristic of the source. Accounts can be compromised, and endorsements can be coordinated. I do not translate account age or forum rank into certainty that an incident occurred.

### Timeline and data recycling

I separately record the observation time, publication time, claimed event date and latest known data creation time. If a December post contains information current only through August, an old dataset may have been reused. However, that does not mean the compromise occurred in August: the latest timestamp is at most an indication of the age of the content.

| Event                    | Example UTC timestamp        |
| ------------------------ | ---------------------------- |
| Latest confirmed record  | 2026-08-11T12:00:00Z         |
| Claimed data acquisition | December 2026, no exact date |
| Post publication         | 2026-12-17T08:00:00Z         |
| SOC observation          | 2026-12-18T10:00:00Z         |

Hypotheses include a new compromise, an old breach, data originating from a supplier and an entirely fabricated post. I do not choose one simply because it is the most alarming.

### Admiralty Code

The Admiralty Code separately assesses source reliability and the credibility of a specific piece of information.

| Source code | Meaning             | Information code | Meaning                 |
| ----------- | ------------------- | ---------------- | ----------------------- |
| A           | Completely reliable | 1                | Independently confirmed |
| B           | Usually reliable    | 2                | Probably true           |
| C           | Fairly reliable     | 3                | Possibly true           |
| D           | Usually unreliable  | 4                | Doubtful                |
| E           | Unreliable          | 5                | Improbable              |
| F           | Cannot be judged    | 6                | Cannot be judged        |

F3 may describe an unknown source providing possible but unconfirmed information. F6 is more appropriate if I lack grounds even to assess plausibility. The code is not an automatic numerical score or an equivalent of incident priority.

Information about the existence of a post and information about an actual compromise may receive different ratings. I justify each rating and identify what new evidence would change it.

### TLP - distribution rules

The Traffic Light Protocol defines the permitted scope of onward information sharing.

| Designation      | Scope                                                                 |
| ---------------- | --------------------------------------------------------------------- |
| TLP:RED          | Specified recipients only                                             |
| TLP:AMBER+STRICT | Within the recipient's organization, on a need-to-know basis          |
| TLP:AMBER        | The recipient's organization and its clients, on a need-to-know basis |
| TLP:GREEN        | Within the relevant community, not through public channels            |
| TLP:CLEAR        | No TLP-imposed distribution restrictions                              |

TLP is not a security classification, a legal basis for data processing or an assessment of credibility. TLP:CLEAR does not override copyright or personal data protection. Recipients do not independently broaden the distribution scope beyond what the sender authorized.

## Validation - evidence and the limits of attribution

### Preserving digital evidence

For material that can appropriately be collected, I record the case identifier, source, UTC observation time, collector and SHA-256 digest. A screenshot documents what was visible at a particular moment; it does not prove that the content was true. A digest documents file integrity from the moment it was calculated, not website authenticity.

```bash
# Linux; files from the fictional exercise.
date -u +'%Y-%m-%dT%H:%M:%SZ' > observed-at.txt
sha256sum observation.txt observed-at.txt > SHA256SUMS
sha256sum -c SHA256SUMS
# macOS: shasum -a 256 observation.txt observed-at.txt
```

Chain of custody also covers transfers, people with access, storage locations and copies created. I preserve the original unchanged and analyze a working copy. I do not include complete personal information or credentials in a report. If a redacted excerpt is necessary, I identify it as a separate artifact with its own digest.

Hashing an email address does not necessarily anonymize it: values from a small or predictable input space may be guessed. Data minimization therefore involves more than simply replacing data with hashes.

### Correlation is not attribution

Public campaign reports may contain aliases, key fingerprints, account identifiers and cryptocurrency addresses. The co-occurrence of these elements does not automatically imply that they belong to the same person.

| Signal                                        | Strength and limitation                        |
| --------------------------------------------- | ---------------------------------------------- |
| Similar avatar or writing style               | Weak indicator; easy to copy                   |
| Identical identifier in two statements        | Textual association; copying is possible       |
| Independent messages signed with the same key | Stronger indication of shared control of a key |
| Shared cryptocurrency address                 | May indicate a shared service or intermediary  |

Account takeovers, shared keys and shared infrastructure are possible. Even verified control of a key does not establish a natural person's identity. I do not attempt to identify private individuals based on such indicators. For organizational protection, establishing a campaign's relationship to organizational assets is usually more important.

### Competing hypotheses

| Hypothesis        | What could support it                                | What could weaken it                          |
| ----------------- | ---------------------------------------------------- | --------------------------------------------- |
| New compromise    | Independent anomalies in organizational telemetry    | Claim inconsistent with system architecture   |
| Recycled data     | Match with a previously documented incident          | Confirmed data created after the old breach   |
| Supplier incident | Shared external system context                       | Confirmation of a different data source       |
| Fabricated claim  | Contradictions and lack of independent corroboration | Credible evidence from organizational systems |

The absence of an alert does not prove the absence of an incident. It may reflect insufficient retention, telemetry coverage or detection capability. I document which sources were checked and the actual time period they cover.

## Fix - organizational monitoring and response

### Monitoring scope

I start with a list of assets belonging to the organization: its official name and variations, domains, public systems, IP ranges and product names. I establish asset ownership to distinguish a genuine match from an accidental name collision. I limit information about individuals to what is necessary for the monitoring objective.

```mermaid
flowchart TD
    A[Approved CTI source] --> B[Normalization and deduplication]
    B --> C[Match against owned assets]
    C --> D[Assess credibility and impact]
    D --> E[SOC verification]
    E --> F{Confirmed incident?}
    F -->|Yes| G[Incident Response]
    F -->|No or insufficient data| H[Further analysis or monitoring]
    G --> I[Report and remediation]
    H --> I
```

Priority depends on potential impact and exposure, not just source confidence. A low-confidence signal concerning active access to a critical system may still justify urgent verification.

### What I check in the SOC

| Claim             | Actions within our own environment                                               |
| ----------------- | -------------------------------------------------------------------------------- |
| VPN access        | Authentication history, sessions, MFA anomalies, account status                  |
| Infostealer logs  | EDR alerts, device status, session and credential exposure                       |
| Customer database | Database access audit, exports, transfers, data scope                            |
| Ransomware        | EDR alerts, unexpected file operations, privileged accounts, backup availability |
| Supplier data     | Contact with the relationship owner, service scope and incident confirmation     |

A password reset does not necessarily invalidate every session token. Response to suspected session theft should account for session revocation mechanisms, device analysis and access scope. The appropriate team performs system state-changing actions according to IR procedures.

### CTI reporting and escalation

A report should enable the recipient to make a decision without browsing criminal websites. It includes a brief summary, dates, source, separately stated claims, findings, uncertainties, Admiralty rating, TLP designation and recommended actions. I defang indicators when opening them could be dangerous.

```yaml
case_id: CTI-LAB-018
classification: "TLP:AMBER+STRICT"
observed_at: "2026-12-18T10:00:00Z"
asset: "example.org"
source_type: "fictional aggregator alert"
claim: "The author claims access to an organizational system."
verified:
  - "The domain name appears in the recorded observation."
not_verified:
  - "Existence of access"
  - "Credential acquisition date"
  - "Author identity"
assessment: "F3"
assessment_reason: "No source history; plausible but unconfirmed claim."
recommended_actions:
  - "Check authentication telemetry in the organization’s own environment."
  - "Verify the state of the named asset with its owner."
status: "pending-validation"
```

Depending on the event type and organizational obligations, information is sent to the internal SOC/CSIRT, the relevant CSIRT, CERT Polska, the data protection officer or law enforcement. CERT Polska's public incident reporting channel is https://incydent.cert.pl/.

Article 33 of the GDPR requires notification of a personal data breach to the supervisory authority without undue delay and, where feasible, within 72 hours of becoming aware of the breach, unless it is unlikely to result in a risk to individuals' rights and freedoms. An aggregator entry does not automatically establish awareness of a personal data breach. Nor does this mean its assessment can be postponed indefinitely. The appropriate personnel should promptly establish the facts and applicable reporting obligations.

## Mini-lab - defensive analysis of a fictional alert

### Scenario

This standalone exercise uses synthetic data exclusively. The Example organization owns example.org. It receives three relevant alerts: two concern the same data breach claim, and the third concerns a separate access claim. There is no information confirming compromise. The task is to deduplicate observations, preserve provenance and prepare an analytical queue.

```python
from collections import defaultdict
from datetime import datetime
import hashlib
import json

alerts = [
    {"id": "A1", "origin": "claim-01", "source": "feed-a", "asset": "example.org", "kind": "dump", "time": "2026-12-18T08:00:00+00:00"},
    {"id": "A2", "origin": "claim-01", "source": "feed-b", "asset": "EXAMPLE.ORG", "kind": "dump", "time": "2026-12-18T09:00:00+00:00"},
    {"id": "A3", "origin": "claim-02", "source": "feed-a", "asset": "example.org", "kind": "initial-access", "time": "2026-12-18T10:00:00+00:00"},
    {"id": "A4", "origin": "claim-03", "source": "feed-a", "asset": "other.example", "kind": "dump", "time": "2026-12-18T10:00:00+00:00"},
]

owned = {"example.org"}
groups = defaultdict(list)
for alert in alerts:
    asset = alert["asset"].lower().rstrip(".")
    if asset not in owned:
        continue
    groups[(asset, alert["origin"], alert["kind"])].append(alert)

queue = []
for (asset, origin, kind), items in sorted(groups.items()):
    canonical = json.dumps(items, sort_keys=True, ensure_ascii=False).encode()
    queue.append({
        "asset": asset,
        "origin": origin,
        "kind": kind,
        "observations": len(items),
        "feeds": sorted({a["source"] for a in items}),
        "first_seen": min(items, key=lambda a: datetime.fromisoformat(a["time"]))["time"],
        "sha256": hashlib.sha256(canonical).hexdigest(),
        "confirmed_incident": False,
        "priority": "urgent-review" if kind == "initial-access" else "review",
    })

assert len(queue) == 2
assert sum(q["observations"] for q in queue) == 3
assert queue[0]["feeds"] == ["feed-a", "feed-b"]
assert all(not q["confirmed_incident"] for q in queue)
assert sum(q["priority"] == "urgent-review" for q in queue) == 1
print(json.dumps(queue, indent=2))
print("5 CTI queue tests: OK")
```

The result should contain two cases concerning the organization's own domain, rather than three incidents. The first case preserves both distribution sources, but the shared original claim identifier prevents treating them as independent corroboration.

This is a deterministic simulation, not a production CTI system. In reality, the original source identifier may be unknown; deduplication requires verification, and automatic prioritization must account for asset criticality.

### Reader exercise

1. Run the onion address validator against synthetic data.
2. Run the queue simulation and determine why the second feed does not confirm an incident.
3. Add an alert naming a different domain and check the scope filter.
4. Save the result as an artifact, calculate its SHA-256 digest and record the UTC time.
5. Prepare a CTI report with an F3 or F6 rating and justification.
6. List three hypotheses and the telemetry needed to distinguish them.
7. Identify who may receive the report under the chosen TLP designation.

The completion criterion is not finding the perpetrator. It is correctly separating observations from claims, preserving information provenance and planning defensive verification.

## Lessons learned

- Tor protects selected aspects of communication, but does not eliminate application-level and operational errors.
- A valid onion address does not guarantee the authenticity of the claimed owner.
- A digital signature establishes a relationship between data and a key, not automatically a human identity.
- Multiple copies of the same claim are not multiple independent pieces of evidence.
- The publication date of a breach claim and the creation date of its data are different pieces of information.
- The Admiralty Code assesses credibility, TLP limits distribution, and IR priority follows from risk.
- A report should enable its recipient to act rather than repeat cybercriminal marketing.

## Mini-checklist

- [ ] 1.  I defined the research question and asset scope.
- [ ] 2.  I use approved defensive sources.
- [ ] 3.  I separated the analysis environment from the host and production systems.
- [ ] 4.  The environment's software is up to date.
- [ ] 5.  I do not open unknown files or active content.
- [ ] 6.  I do not use exposed credentials.
- [ ] 7.  I do not download complete collections of personal data.
- [ ] 8.  I verified the legitimate service's address with its owner.
- [ ] 9.  I distinguish onion address format validation from authenticity.
- [ ] 10. I recorded the source and UTC observation time.
- [ ] 11. I preserved permissible evidence and SHA-256 digests.
- [ ] 12. I separated originals from working copies.
- [ ] 13. I distinguished claims from confirmed facts.
- [ ] 14. I checked whether the named asset is within scope.
- [ ] 15. I distinguished publication time from the age of the data.
- [ ] 16. I considered the possibility of recycled breach data.
- [ ] 17. I checked dependencies between intelligence sources.
- [ ] 18. I assessed source reliability and information credibility separately.
- [ ] 19. I do not equate correlation with attribution.
- [ ] 20. I documented alternative hypotheses and limitations.
- [ ] 21. I minimized the data included in the report.
- [ ] 22. I assigned the appropriate TLP designation.
- [ ] 23. I identified verification activities for the SOC.
- [ ] 24. I established the escalation path and case owner.
- [ ] 25. I documented the decision and conditions for reassessment.

## Further reading

- Tor Project: https://www.torproject.org/
- Tor protocol specifications: https://spec.torproject.org/
- Tails: https://tails.net/
- Whonix: https://www.whonix.org/
- Qubes OS: https://www.qubes-os.org/
- GnuPG: https://gnupg.org/
- KeePassXC: https://keepassxc.org/
- FIRST Traffic Light Protocol: https://www.first.org/tlp/
- Have I Been Pwned: https://haveibeenpwned.com/
- CERT Polska: https://cert.pl/

**A good CTI analyst does not measure effectiveness by the number of listings discovered. They measure it by the quality of the evidence, the accuracy of the threat assessment and whether the organization can base an appropriate response on their findings.**

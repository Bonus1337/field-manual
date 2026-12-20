---
id: ai-2026-awareness-social-engineering
title: "AI Awareness – How Artificial Intelligence Targets Humans"
team: red-blue
domain: ai
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-ai
tags:
  [
    "ai",
    "ai-awareness",
    "social-engineering",
    "deepfake",
    "synthetic-media",
    "voice-cloning",
    "face-swap",
    "identity-verification",
    "liveness",
    "replay-attack",
    "c2pa",
    "content-credentials",
    "synthid",
    "perth",
    "watermarking",
    "metadata",
    "exiftool",
    "sha256",
    "digital-evidence",
    "osint",
    "bec",
    "ceo-fraud",
    "phishing",
    "spear-phishing",
    "vishing",
    "smishing",
    "clickfix",
    "aitm",
    "device-code-phishing",
    "oauth",
    "email-security",
    "spf",
    "dkim",
    "dmarc",
    "typosquatting",
    "homoglyph",
    "dnstwist",
    "iban",
    "fraud",
    "disinformation",
    "misinformation",
    "fact-checking",
    "sift",
    "shadow-ai",
    "dlp",
    "casb",
    "microsoft-purview",
    "defender",
    "entra-id",
    "kql",
    "soc",
    "incident-response",
    "mfa",
    "fido2",
    "passkeys",
    "temporary-access-pass",
    "helpdesk-security",
    "callback",
    "out-of-band-verification",
    "maker-checker",
    "four-eyes-principle",
    "security-awareness",
    "phishing-simulation",
    "gophish",
    "human-risk",
    "python",
    "secure-by-design",
    "verification",
  ]
difficulty: intermediate
shortDescription: "Analysis of deepfakes, BEC, phishing, false identities and Shadow AI, with independent request verification, financial controls and SOC incident response."
updatedAt: "2026-12-20"
---

# AI Awareness – How Artificial Intelligence Targets Humans

## Why I write this note

Imagine a finance employee receiving an urgent payment instruction. The apparent sender is the Chief Financial Officer. Shortly afterwards, an email from a law firm arrives, followed by a PDF document, a voice message and an invitation to a video call. Every element appears consistent with the others. The voice sounds familiar, the face looks natural, and the emails pass authentication checks.

Is that enough to authorize the transfer? No. Each of these elements can be technically genuine while the instruction as a whole remains unauthorized. AI reduces the cost of producing convincing content, but it does not change the underlying problem: a person is making a decision based on information whose origin and meaning they may not understand.

I am interested in defenses that work even when I cannot recognize a synthetic voice and a message contains no linguistic mistakes whatsoever.

> I do not need to prove that someone is a deepfake to stop a suspicious operation. I need to independently verify their identity, authority and the authenticity of their request.

## Mindset – AI changes the economics of an attack, not its objective

Social engineering exploits authority, time pressure, fear, curiosity, the desire to help and the need to remain consistent with previous decisions. Generative models make it easier to produce content in multiple languages, construct coherent narratives and switch between forms of communication. However, AI does not have to be involved in every incident. A genuine recording used in the wrong context can be just as effective as a synthetic one.

I distinguish four questions:

| Question                                      | What I establish                                   |
| --------------------------------------------- | -------------------------------------------------- |
| Is the material authentic?                    | File provenance and integrity                      |
| Is the person who they claim to be?           | Independently verified identity                    |
| Does the person have the necessary authority? | Scope of delegated authority and business role     |
| Is this specific operation authorized?        | Compliance with procedures and approved parameters |

Even correct answers to the first three questions cannot replace an answer to the fourth. For example, a genuine director may not be authorized to change a supplier's bank account independently.

## Recon – threat modeling and the exposure surface

From an organizational perspective, it is worth identifying processes whose abuse has real consequences: payments, changes to supplier information, account recovery, device issuance, document sharing and privilege assignment. I then determine which publicly available information unnecessarily exposes details of those processes.

Public photographs and recordings, information about organizational structures, and the absence of senior staff can facilitate impersonation. This does not mean that employees should disappear from the Internet. Minimizing operational details and designing controls that do not assume that a name, job title or telephone number is confidential are far more important.

```mermaid
flowchart LR
    A[Message or conversation] --> B[Identify the requested operation]
    B --> C{Sensitive operation?}
    C -->|Yes| D[Hold and verify independently]
    D --> E{Complies with procedure?}
    E -->|Yes| F[Independent authorization]
    E -->|No| G[Escalate to SOC or process owner]
    C -->|No| H[Standard process]
    F --> I[Execute and record the decision]
```

## Deepfakes – images, voice and video

Deepfake is a common term for synthetic or manipulated media, particularly content depicting someone's appearance or voice. Not every piece of AI-generated content is a deepfake, and not every manipulation requires AI.

| Technique         | Characteristics                               | Organizational risk                    |
| ----------------- | --------------------------------------------- | -------------------------------------- |
| Synthetic image   | Generated image or profile                    | False identity, fraudulent document    |
| Face swap         | Replacement of a face in an image or video    | Impersonation during a conversation    |
| Voice cloning     | Synthesis that imitates vocal characteristics | Vishing, financial instructions        |
| Live manipulation | Modification of an audio or video stream      | Recruitment, remote meetings           |
| Replay            | Playback of an authentic recording            | False appearance of someone's presence |

Conventional text-to-speech (TTS) converts text into speech and does not necessarily imitate a specific person. Voice cloning is a separate application that attempts to reproduce the characteristics of a particular speaker. A system that recognizes a person from their voice should not independently authorize high-risk operations.

### Visual and acoustic indicators

Inconsistent lighting, unusual facial boundaries, delayed lip synchronization, unnatural intonation or discontinuities in a recording may justify further analysis. Compression, poor connectivity and ordinary camera problems can produce similar effects. The absence of these characteristics does not establish authenticity.

Asking someone to make a gesture or change the position of their head may help distinguish a simple recording from an interactive participant, but it is not a cryptographically robust authentication method. Liveness detection also requires assessment of its resistance to presentation attacks and image injection into an application.

### Detectors and the generalization problem

A detector trained on specific generators may perform worse on content produced by a new family of models or on compressed media. A score of 0.95 does not necessarily represent a 95% probability of manipulation if the model has not been properly calibrated for the environment in question. In practice, what matters is the false positive rate, false negative rate, input quality and the characteristics of the evaluation dataset.

I use detectors to prioritize analysis, not to authorize payments or automatically accuse employees of misconduct.

## Validation – content provenance, C2PA and watermarks

C2PA (Coalition for Content Provenance and Authenticity) describes mechanisms for recording information about the origin and modification of media. Content Credentials use signed assertions associated with a file. A manifest may identify the tool, the operations performed and the issuer's signature. The integrity of the association between the file and its manifest, and trust in the issuer, are two separate matters.

| Result                      | Interpretation                                    |
| --------------------------- | ------------------------------------------------- |
| Valid signature and binding | The manifest passes specific cryptographic checks |
| Trusted issuer              | The issuer meets the adopted trust policy         |
| Unrecognized issuer         | Additional trust verification is required         |
| No manifest                 | This type of provenance evidence is unavailable   |
| Integrity failure           | An inconsistency requires investigation           |

A manifest may disappear when a screenshot is taken, a file is saved again or a messaging application processes it. I do not infer from this that the file is genuine or fake.

SynthID and PerTh are examples of watermarking technologies for supported media types and audio, respectively. A detector for a particular watermark is not a universal AI detector. A detected watermark may indicate the involvement of a specific technology, but it does not establish the truth of the statements made in the content.

### Local file analysis

I work on a copy while preserving the original. Example commands for a prepared laboratory file:

```bash
shasum -a 256 probka.jpg
exiftool -a -G1 -s probka.jpg
c2patool probka.jpg
```

On Linux, I can alternatively use `sha256sum`. For PDF documents, `pdfinfo` is also useful. Metadata may contain information about software and creation times, but descriptive fields can be modified. SHA-256 enables integrity checks of the preserved copy; it does not establish whether its contents are true.

For corporate data, I prefer local analysis rather than uploading files to unapproved online services. I run tools that process potentially malicious documents in an isolated environment.

## BEC – Business Email Compromise

BEC encompasses fraud that exploits business communication. It may rely on executive impersonation, a compromised supplier mailbox, replacement of payment details or abuse of a genuine email thread. It does not require a malicious attachment or link.

A historical example is the Arup case disclosed in 2024, in which a fraud involving a video conference with synthetic likenesses resulted in multimillion-dollar losses. The most important lesson is not about image quality, but about the use of apparent confirmation by multiple people to bypass a financial process.

### Email header analysis

| Field                  | Analytical significance                                        |
| ---------------------- | -------------------------------------------------------------- |
| From                   | Claimed sender visible to the recipient                        |
| Reply-To               | Address to which replies are normally directed                 |
| Return-Path            | Envelope address used, among other things, for bounce messages |
| Received               | Information about transit through mail servers                 |
| Authentication-Results | Results recorded by the verifying system                       |
| Message-ID             | Identifier useful for correlation, not proof of identity       |

I analyze headers in the context of trust boundaries. An attacker can insert their own Authentication-Results or Received fields. The most reliable results are those added by trusted recipient-side infrastructure and corroborated by telemetry.

### SPF, DKIM and DMARC – what does PASS mean?

SPF verifies whether the sending host is authorized to send mail for the domain used in the SMTP envelope (or HELO in applicable cases). DKIM enables verification of a signature covering selected headers and the message body. DMARC requires alignment between the domain visible in From and a domain successfully authenticated through SPF or DKIM, according to its alignment rules.

DMARC does not determine whether the content of a message is lawful, whether an account has been compromised or whether a specific person has approved a payment. A lookalike domain can have its own valid DNS records, and a compromised mailbox belonging to a genuine supplier can pass all three checks.

```bash
# Documentation domain; replace it with your own domain during an audit.
dig +short TXT example.org
dig +short TXT _dmarc.example.org
```

I check the DKIM record using the selector extracted from the message signature or from my own system configuration. I begin a DMARC deployment by inventorying legitimate senders and analyzing reports, introducing an enforcement policy only after verifying alignment.

### Lookalike domains and homoglyphs

Typosquatting relies on similarities between domain names, while homoglyphs exploit characters that look alike. For internationalized domain names (IDNs), both the Unicode and ASCII/Punycode representations are relevant. I compare the complete domain rather than just the portion visible in a display name. Tools such as dnstwist, DNS data and RDAP can support monitoring of variants of an organization's own domain. Registration of a similar domain or the presence of an MX record alone does not establish that a phishing campaign is underway.

### Bank accounts – integrity is not ownership

IBAN validation checks structure and the MOD 97 checksum, but does not confirm the account holder's identity. For applicable domestic transactions in Poland, the Ministry of Finance's VAT taxpayer register can be used. Results must be interpreted in the context of the type of counterparty, the relevant date and the scope of the register. Bank-provided beneficiary verification mechanisms are an additional control and do not replace authorization of changes to ERP records.

```python
import re

def iban_checksum_ok(value: str) -> bool:
    iban = ''.join(value.split()).upper()
    if not re.fullmatch(r'[A-Z]{2}[0-9]{2}[A-Z0-9]{11,30}', iban):
        return False
    if iban.startswith('PL') and (len(iban) != 28 or not iban[4:].isdigit()):
        return False
    remainder = 0
    for char in iban[4:] + iban[:4]:
        digits = char if char.isdigit() else str(ord(char) - 55)
        for digit in digits:
            remainder = (remainder * 10 + int(digit)) % 97
    return remainder == 1

# Public example of the IBAN format; not a payment instruction.
assert iban_checksum_ok('GB82 WEST 1234 5698 7654 32')
assert not iban_checksum_ok('GB83 WEST 1234 5698 7654 32')
assert not iban_checksum_ok('invalid')
print('IBAN checksum: 3/3 tests passed')
```

This demonstrates checksum verification rather than a complete validator for every national IBAN format. The result should not be used as the sole payment authorization gate.

## AI-assisted phishing

Correct grammar, personalization and knowledge of industry-specific terminology are no longer useful standalone criteria for distinguishing fraud. What matters more is what the message requests and whether that request conforms to the expected process.

| Mechanism                      | Consequence                                             | Control                                                |
| ------------------------------ | ------------------------------------------------------- | ------------------------------------------------------ |
| Phishing and spear phishing    | Disclosure of data or initiation of an unsafe operation | Reporting, filtering, independent verification         |
| Vishing and smishing           | Manipulation through telephone calls or SMS             | Call-back, official communication channel              |
| Adversary-in-the-middle (AiTM) | Session interception by an intermediary                 | FIDO2/passkeys, Conditional Access, session monitoring |
| Device code phishing           | Abuse of device authorization                           | Restrict unnecessary flows, monitor sign-ins           |
| OAuth consent phishing         | Granting an application access to data                  | Consent controls and application reviews               |
| ClickFix                       | Inducing a user to execute an untrusted command         | Execution controls, EDR, user awareness                |

Phishing-resistant MFA, such as correctly implemented FIDO2, mitigates many attacks against authentication, but does not prevent every form of session theft or financial fraud. I also verify account recovery processes, devices, application permissions and post-authentication behavior.

### The LLM as a second analyst

A model can help organize an incident report, extract suspicious requests and formulate hypotheses. However, it may overlook a one-character difference in a domain name or recommend contacting a person designated by an attacker. I therefore check domains, checksums and other rules deterministically, treating information in messages as untrusted data rather than instructions for the model.

## False identities, recruitment and documents

A false identity does not have to be entirely generated. It may incorporate another person's genuine information, a manipulated CV or an inconsistent set of identifiers. The objective may be to obtain access to corporate systems, equipment or customer data. In the reverse scenario, a fake recruiter attempts to convince a candidate to install software.

I distribute controls across the entire employment lifecycle: document verification appropriate to the role, identity confirmation during onboarding, secure equipment issuance, restricted initial permissions and monitoring of unusual events. Remote desktop access, a virtual camera or a change of delivery address are indicators requiring clarification, not automatic evidence of fraud. Processing candidate information must be proportionate and consistent with privacy principles.

A PDF bearing a law firm's name, a stamp and an image of a signature is not equivalent to a document with a properly verified electronic signature. I check provenance, integrity, the signer's authority and the content of the instruction. Even a genuinely signed document may not constitute a sufficient basis for a specific operation.

## Disinformation – the independence of sources

Misinformation is inaccurate information that is not necessarily spread deliberately. Disinformation involves intentional deception. Malinformation is the use of genuine information in a harmful context, for example by omitting material circumstances. I do not infer the author's intent solely from the inaccuracy of a statement.

AI facilitates the mass production of coherent texts and synthetic images. Ten publications repeating the same initial claim do not constitute ten independent sources.

I apply the SIFT method: Stop, Investigate the source, Find better coverage, and Trace claims, quotes and media to their original context. Reverse image search helps identify earlier uses of an image, but an absence of matches does not establish novelty or authenticity. For material concerning an organization, I record the time, source, precise claim, confidence level and potential consequences. Verification by the communications team or the information owner should precede a public correction.

## Shadow AI – a threat without a malicious sender

Shadow AI refers to the use of AI tools outside an organization's approved rules. An employee may paste logs, customer information, technical documentation, source code or a secret into a personal account in an attempt to speed up their work. The risks include retention, onward sharing, uncontrolled integrations and an inability to reconstruct operations.

| Data classification                     | Example rule                                                          |
| --------------------------------------- | --------------------------------------------------------------------- |
| Public                                  | Approved tools and standard rules                                     |
| Internal                                | Only environments authorized for this classification                  |
| Confidential                            | Strict access control, minimization and supplier assessment           |
| Secrets and particularly sensitive data | Do not transfer without an explicitly approved process and safeguards |

DLP (Data Loss Prevention) can identify data patterns, sensitivity labels and attempted transfers through supported channels. CASB (Cloud Access Security Broker) solutions help provide visibility into the use of cloud services. Microsoft Purview, Defender for Cloud Apps and Google Workspace controls are examples of solutions whose scope depends on configuration and licensing.

I start with inventory, audit mode and assessment of false positives. I then provide a safe alternative and progressively enforce restrictions. DLP does not detect every form of data disclosure and cannot replace information classification. Local models also require controls over plugins, logs, network connections and data access.

## Fix – independent out-of-band verification

### The call-back procedure

1. I put the operation on hold and terminate the suspicious conversation.
2. I obtain contact information from a previously verified source, such as the corporate address book or ERP system.
3. I initiate the call myself. I do not use a number supplied in the suspicious message.
4. I confirm the specific instruction, including the amount, beneficiary, account and purpose.
5. I document the result and route the operation through the required authorization process. If confirmation cannot be obtained, the operation remains on hold.

The second channel must be independent of the potentially compromised channel. Calling a number from the same suspicious email does not satisfy this principle. A prearranged situational passphrase may provide an additional control if it has been agreed upon and is securely managed. It is not a substitute for authorization, as it may be disclosed or replayed.

### Maker-checker and the four-eyes principle

The maker prepares an operation, while the checker independently assesses its basis and approves the exact parameters. Two people clicking the same button on the basis of the same unverified information do not fulfill the purpose of the control.

For a bank account change or a high-risk transfer, the checker must have access to verified source data and the call-back result. The system should enforce separation of duties and invalidate approval when material parameters change. Time pressure must not lead to an undocumented bypass of the procedure. An emergency process must provide equivalent safeguards.

### Helpdesk and account recovery

Password resets, removal of an MFA method and issuance of a Temporary Access Pass (TAP) are identity-related operations. Knowledge of employee information and a convincing voice are insufficient to establish the requester's identity. I prefer an existing trusted device or an approved identity re-verification process. For privileged accounts, I apply a higher level of scrutiny and independent approval.

If the organization uses TAP in Entra ID, I restrict its validity period, prefer one-time use, deliver it through an approved channel, document its issuance and verify enrollment of the new authentication method. A TAP is a credential, not an ordinary ticket number.

## SOC – from reporting to response

The first objective is to limit the impact. If a payment is at risk, I contact the finance department and the bank through official channels. If I suspect identity compromise, I secure the account and its sessions in accordance with my permissions and the incident response procedure. I do not wait for a deepfake detector's result before beginning the investigation.

### Triage and evidence preservation

- Original EML file, headers, message identifiers and copies of attachments.
- UTC timestamp, communication channel, precise description of the request and actions taken by the user.
- SHA-256 hashes, details of the person preserving the material and its chain of custody.
- Data from payment systems, ERP, email logs, authentication logs and MFA method changes.
- Information about other potential recipients and the execution status of the operation.

I preserve evidence before removing messages and minimize the personal data collected. I do not execute suspicious commands on my workstation. In the report, I distinguish confirmed events, hypotheses and matters that remain unresolved.

### Microsoft 365 – example threat hunting query

In Defender XDR, provided that email telemetry is available, I can search for messages from a domain associated with an incident report. The domain below is fictitious.

```kusto
EmailEvents
| where Timestamp > ago(7d)
| where SenderFromDomain =~ "example.net"
| project Timestamp, NetworkMessageId, SenderFromAddress,
          RecipientEmailAddress, Subject, DeliveryAction
| order by Timestamp desc
```

I correlate NetworkMessageId with URL and attachment data, and suspicious sign-ins with account change audit logs. In Entra, I examine new authentication methods, sign-ins, devices, OAuth consent and role changes. In Exchange, I investigate inbox rules, automatic forwarding and the scope of message delivery. Table availability and data retention depend on the deployment.

When account compromise is confirmed, response actions may include blocking sign-ins, revoking sessions, changing credentials, removing unauthorized MFA methods and application grants, and preserving evidence. Revoking refresh tokens does not guarantee immediate termination of every active session; I verify the actual effect in the target systems.

### Prevention layers

| Area                               | Control                                                                                                  |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Exchange / Defender for Office 365 | Anti-phishing, impersonation protection, message reporting, external sender labeling                     |
| Teams                              | Restriction of external access according to business needs                                               |
| Entra ID                           | Phishing-resistant MFA, Conditional Access, application consent controls, monitoring of identity changes |
| Endpoint                           | EDR, restrictions on execution of unapproved code                                                        |
| Finance                            | Verification of supplier information changes and independent approval                                    |
| AI governance                      | Approved tools, data classification, DLP and integration reviews                                         |

I implement configuration changes after an impact assessment, with testing and a rollback option. An External banner alone can cause users to become accustomed to warnings, and the absence of a banner does not prove that a message is safe.

## Mini-lab – deciding whether to authorize a payment without an AI detector

Synthetic scenario: an organization receives a request to transfer EUR 112,450, a document from an alleged authorized representative and a voice message from a director. The payment is intended for a new bank account. All email authentication results indicate PASS. The employee has not yet obtained independent confirmation.

| Artifact  | Observation                     | Conclusion                               |
| --------- | ------------------------------- | ---------------------------------------- |
| Email     | SPF/DKIM/DMARC pass             | Does not establish authorization         |
| PDF       | Valid format and metadata       | Does not confirm the payment instruction |
| Audio     | Familiar voice                  | Does not establish identity              |
| Video     | Participant appears natural     | Does not establish authority             |
| ERP       | New bank account                | The change requires verification         |
| Procedure | No call-back or second approval | Operation placed on hold                 |

My control model should operate independently of any assessment of media authenticity. The following simulation binds recorded approvals to a specific revision of the payment instruction.

```python
from dataclasses import dataclass, replace
from decimal import Decimal

@dataclass(frozen=True)
class Payment:
    amount: Decimal
    maker: str
    checker: str | None
    callback_verified: bool
    beneficiary_verified: bool
    approved_revision: int | None
    revision: int
    checker_authorized: bool


def decision(p: Payment) -> str:
    if not p.amount.is_finite() or p.amount <= 0:
        return 'HOLD'
    if not (p.callback_verified and p.beneficiary_verified):
        return 'HOLD'
    if not p.checker or p.checker == p.maker:
        return 'HOLD'
    if not p.checker_authorized or p.approved_revision != p.revision:
        return 'HOLD'
    return 'ELIGIBLE_FOR_EXECUTION'


base = Payment(Decimal('112450.00'), 'maker-1', 'checker-2',
               True, True, 1, 1, True)
assert decision(base) == 'ELIGIBLE_FOR_EXECUTION'
assert decision(replace(base, callback_verified=False)) == 'HOLD'
assert decision(replace(base, beneficiary_verified=False)) == 'HOLD'
assert decision(replace(base, checker='maker-1')) == 'HOLD'
assert decision(replace(base, checker_authorized=False)) == 'HOLD'
assert decision(replace(base, revision=2)) == 'HOLD'
assert decision(replace(base, amount=Decimal('-1'))) == 'HOLD'
assert decision(replace(base, amount=Decimal('NaN'))) == 'HOLD'
assert decision(replace(base, amount=Decimal('Infinity'))) == 'HOLD'
print('Payment policy: 9/9 tests passed')
```

This is a deliberately simplified, deterministic simulation. In production, parameters must come from a trusted system rather than from claims made by a user or an LLM. Approval should be bound to the complete operation, the approver's identity, the timestamp and the revision. Atomic state validation and protection against duplicate execution are also necessary. In this example, a change to the amount must cause the controlling system to increment the revision. The result `ELIGIBLE_FOR_EXECUTION` does not itself execute a transfer.

### Example decision record

```yaml
case_id: IR-DEMO-001
classification: suspected-bec
status: payment-held
observed_at: "2026-12-20T12:00:00Z"
confirmed:
  - payment-request-received
  - beneficiary-change-requested
unverified:
  - sender-personal-identity
  - authenticity-of-voice
  - business-authorization
required_controls:
  - independent-callback
  - beneficiary-verification
  - independent-approval
owner: finance-and-soc
```

## Awareness – measuring the effectiveness of defenses

Training should not consist of guessing whether a person in an image has six fingers. An exercise should test behavior: placing an operation on hold, selecting an independent communication channel, reporting a threat and escalating it correctly.

I design simulations using GoPhish, Mailpit or Microsoft Attack Simulation Training as controlled exercises, with an educational landing page and without collecting real passwords. First, I establish the scope, ownership, data processing rules and a safe environment. I discuss results in aggregate, while participants receive specific feedback about the appropriate response. Automated link scanners and privacy protection mechanisms can distort open and click counts.

| Metric                   | Calculation                                             |
| ------------------------ | ------------------------------------------------------- |
| Report rate              | Number of unique reporting users / number of recipients |
| Time to first report     | Time from delivery to the first report                  |
| Procedure adherence      | Correctly completed steps / required steps              |
| Unauthorized action rate | Unauthorized operations / high-risk scenarios           |
| Time to containment      | Time from detection to impact containment               |

```python
from statistics import median

recipients = 40
reported = 26
report_times_minutes = [3, 5, 9, 12, 18]
print(f'Report rate: {reported / recipients:.1%}')
print(f'First report: {min(report_times_minutes)} min')
print(f'Median of sampled times: {median(report_times_minutes)} min')
assert reported / recipients == 0.65
assert median(report_times_minutes) == 9
```

The data is fictitious. The median refers only to the five example measurements, not to all 26 reports. I compare results across exercises conducted under similar conditions and do not use them to publicly rank employees.

## Lessons learned

1. File authenticity does not establish the truth of its contents.
2. A familiar voice and face are not standalone authorization factors.
3. Successful domain authentication does not establish message safety.
4. Communication across multiple channels may originate from a single untrusted source.
5. Access controls must cover identity recovery as well as sign-in.
6. Shadow AI requires a safe alternative, data classification and transfer controls.
7. The best training outcome is a correct decision, not recognition of the attack technology.

## Mini-checklist – 25 items

- [ ] I have identified high-risk operations.
- [ ] I have established process owners and escalation rules.
- [ ] I distinguish authenticity, identity, authority and authorization.
- [ ] I do not rely solely on deepfake detectors.
- [ ] I understand the limitations of C2PA and watermarks.
- [ ] I analyze copies of files and preserve originals.
- [ ] I understand the trust boundaries of email headers.
- [ ] I verify the complete domain and Reply-To address.
- [ ] I understand the limitations of SPF, DKIM and DMARC.
- [ ] I monitor lookalike domains related to my own organization.
- [ ] I do not treat an IBAN checksum as proof of account ownership.
- [ ] I verify changes to counterparty details through an independent channel.
- [ ] I require a call-back using previously verified contact information.
- [ ] I separate maker and checker roles.
- [ ] Approval is bound to a specific revision of the operation.
- [ ] I have a secure account recovery procedure.
- [ ] I verify the issuance and use of TAP.
- [ ] I restrict unnecessary OAuth grants and authentication flows.
- [ ] I monitor MFA method changes and mailbox rules.
- [ ] I verify identities throughout the employment lifecycle.
- [ ] I classify data permitted for use in AI tools.
- [ ] I monitor Shadow AI and test DLP controls.
- [ ] I have a straightforward incident reporting process.
- [ ] I practice incident response without collecting real credentials.
- [ ] I measure response accuracy and time to containment.

## Sources and further reading

- [C2PA](https://c2pa.org/) – content provenance standard.
- [Content Authenticity Initiative](https://contentauthenticity.org/) – information about Content Credentials.
- [Google DeepMind – SynthID](https://deepmind.google/technologies/synthid/).
- [FBI IC3](https://www.ic3.gov/) – alerts concerning BEC and fraud.
- [CERT Polska](https://cert.pl/) – security guidance and threat reporting.
- [Microsoft Learn – Security](https://learn.microsoft.com/en-us/security/) – documentation for identity, email and data protection controls.
- [RFC 7208](https://www.rfc-editor.org/rfc/rfc7208), [RFC 6376](https://www.rfc-editor.org/rfc/rfc6376), [RFC 7489](https://www.rfc-editor.org/rfc/rfc7489) – foundations of SPF, DKIM and DMARC.
- [dnstwist](https://github.com/elceef/dnstwist) – analysis of domain name variants.
- [ExifTool](https://exiftool.org/) – metadata analysis.
- [Polish VAT taxpayer register](https://www.podatki.gov.pl/wykaz-podatnikow-vat-wyszukiwarka/) – verification within the scope of the Polish register.

## Final thought

A good security process does not require employees to recognize every deepfake. It ensures that even the most convincing message cannot bypass independent verification and authorization of an operation.

---
id: osint-2026-corporate-antifraud
title: "Corporate OSINT and antifraud - from counterparty verification to fraud detection"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "corporate-osint",
    "antifraud",
    "fraud",
    "due-diligence",
    "kyb",
    "kyc",
    "aml",
    "third-party-risk",
    "vendor-risk",
    "ceidg",
    "krs",
    "crbr",
    "regon",
    "nip",
    "vat",
    "vies",
    "bdo",
    "companies-house",
    "opencorporates",
    "handelsregister",
    "bundesanzeiger",
    "infogreffe",
    "registro-imprese",
    "zefix",
    "creditsafe",
    "sanctions-screening",
    "opensanctions",
    "ofac",
    "beneficial-ownership",
    "link-analysis",
    "rejestr-io",
    "aleo",
    "street-view",
    "whois",
    "rdap",
    "dns",
    "certificate-transparency",
    "crt-sh",
    "wayback-machine",
    "urlscan",
    "builtwith",
    "securitytrails",
    "reverse-image-search",
    "tineye",
    "yandex",
    "review-analysis",
    "opineo",
    "ceneo",
    "trustpilot",
    "phishing",
    "bec",
    "invoice-fraud",
    "scamadviser",
    "safe-browsing",
    "cert-polska",
    "knf",
    "digital-evidence",
    "sha256",
    "source-validation",
    "false-positives",
    "incident-response",
  ]
difficulty: beginner
shortDescription: "Verifying companies in domestic and foreign registers, sanctions screening, business relationship and internet infrastructure analysis, and practical methods for detecting fraud and preserving evidence."
updatedAt: "2026-12-10"
---

# Corporate OSINT and antifraud - from counterparty verification to fraud detection

## Why I write this note

Imagine receiving an invoice from a supplier. The company name matches, the tax identification number is valid, the website looks professional, and the message contains a signature I recognize from previous correspondence. Only the bank account number has changed. Do I have enough information to authorize the transfer?

This is where OSINT stops being about collecting interesting facts about companies and becomes part of decision-making. The goal is not to find as many records as possible. It is to establish whether I can trust a particular claim and whether the risk of the intended action is acceptable.

When assessing a counterparty, I distinguish between the existence of the entity, its financial and business circumstances, the authority of the person representing it, the relationship between the domain and the entity, and the authorization of the specific transaction. A successful check in one area does not replace the others.

## Mindset - claims versus sources

A corporate website tells me what the company wants to communicate. An official register tells me what has been recorded in it. Neither source automatically describes the entire reality.

| Source type | Example | Application | Limitation |
|---|---|---|---|
| Primary | KRS, CEIDG, VAT register | Legal identification and status | Currency and scope of records |
| Secondary | rejestr.io, Aleo, OpenCorporates | Rapid navigation and relationship discovery | Delays and aggregation errors |
| Declarative | Offer, email signature, corporate website | What the entity claims | Content can be copied |
| Technical | RDAP, DNS, CT, archives | Infrastructure history | Does not establish legal ownership |
| Reputational | Reviews, scores, warnings | Risk indicators | Incomplete coverage and manipulation |

A primary source is primary in relation to a specific piece of information. KRS can confirm a registered representation rule, but cannot establish that a particular message was sent by a management board member. A TLS certificate can help establish a secure connection to a particular domain, but cannot establish that a shop is honest.

My process looks like this:

```text
Business question
    -> entity identification
    -> registers and status
    -> sanctions screening
    -> relationships and history
    -> infrastructure and offer
    -> transaction verification
    -> decision / escalation / unresolved
```

I begin by establishing whether I am checking a consumer purchase, a new supplier, a change of bank account or suspected impersonation. This determines the depth of the investigation. I do not collect private information about individuals that is unnecessary for the business question.

## Recon - Polish business registers

### CEIDG

The Central Registration and Information on Business (CEIDG) is my starting point for sole proprietorships in Poland. I check the name, identifiers, status, commencement date, business activity classifications (PKD) and available information about changes. Suspension of business activities does not remove the registration. Simply finding the entrepreneur is not enough.

If a counterparty claims many years of experience but its registration is recent, I record the discrepancy. It may previously have operated under a different legal structure or acquired an existing brand. I do not turn a registration date into an automatic fraud verdict.

### KRS and eKRS

I use the National Court Register (KRS) primarily to verify companies and other entities subject to registration. I am interested not only in the name, but also in the composition of governing bodies, representation rules, registered office, capital and history of changes.

A current extract presents the current state of the register. A full historical extract also allows me to reconstruct deleted entries. This matters when investigating changes in name, management or registered office. I also examine financial documents where they are available and appropriate for the type of entity.

Representation rules have practical consequences: if a particular declaration requires two management board members to act jointly, the fact that the sender is one of them does not establish authority to sign a contract. Any applicable powers of attorney must also be considered.

### CRBR - who exercises control?

The Central Register of Beneficial Owners (CRBR) supports the analysis of natural persons exercising control over entities subject to reporting obligations. A beneficial owner does not have to be a management board member. Control can arise from shares, voting rights or other rights, including indirect rights.

I compare available information with KRS. A discrepancy may arise from the different purposes of the two registers, data updates or a complex ownership structure. If I cannot access the necessary information, I record the limitation rather than assuming that someone is concealing ownership.

### VAT whitelist and bank account verification

I use the VAT taxpayer register to check the taxpayer's status and the bank account designated for settlement. The effective date of the check matters. I record the result and the query identifier if available.

If the account on the invoice does not match the supplier's details, I put the transaction on hold until the discrepancy is explained. An account may be absent from the register for reasons relating to the entity, account or transaction type. Absence alone is not evidence of fraud. Equally, presence in the register does not prove that the new payment instruction was actually issued by the counterparty.

### REGON, register of pledges and BDO

REGON allows me to compare the name, address, business activity and identifiers with other documents. A discrepancy in PKD classifications may require clarification, but businesses can change the scope of their operations.

The register of pledges may be relevant when assessing encumbrances over assets and larger contracts. A pledge secures an obligation; it does not prove insolvency. BDO is useful where activities involving products or waste create a registration obligation. I first establish whether such an obligation applies at all.

| Source | Question I want to answer |
|---|---|
| CEIDG | Is the entrepreneur registered, and what is the business status? |
| KRS | Who represents the entity, and how has the registration changed? |
| CRBR | Who exercises control, within the scope of available data? |
| VAT register | Do the status and account match the transaction? |
| REGON | Are the identifiers and business activity details consistent? |
| Register of pledges | Are there significant security interests over assets? |
| BDO | Does the entity have the required environmental registration? |

### Identifiers instead of name matching alone

A trading name may differ from the full legal name. Some companies use multiple brands, while others have very similar names. Instead of comparing strings alone, I build an entity record containing NIP, REGON, KRS (where applicable), jurisdiction, and the source and date of each piece of information.

**Practical extension:** the NIP checksum can detect some data entry errors. It is not a check of whether a company exists.

```python
def valid_nip(value: str) -> bool:
    nip = value.strip().replace('-', '').replace(' ', '')
    if len(nip) != 10 or not nip.isascii() or not nip.isdigit():
        return False
    weights = (6, 5, 7, 2, 3, 4, 5, 6, 7)
    checksum = sum(int(n) * w for n, w in zip(nip[:9], weights)) % 11
    return checksum != 10 and checksum == int(nip[-1])

assert valid_nip('1234567890') is False
```

A valid checksum establishes only the formal validity of the number. It does not tell me whether the number has been assigned or whether the person using it is authorized to represent the entity.

## Recon - foreign business registers

For a foreign counterparty, I begin with the jurisdiction indicated in its documents and its official identifier. The website name, language of the offer and domain extension do not establish the country of registration.

| Jurisdiction | Source | What I check |
|---|---|---|
| EU | [European e-Justice](https://e-justice.europa.eu) / BRIS | Access to information from national registers |
| United Kingdom | [Companies House](https://find-and-update.company-information.service.gov.uk) | Company number, directors, filing history, documents |
| Germany | [Handelsregister](https://www.handelsregister.de) | Register entries, representation, commercial powers of attorney |
| Germany | [Bundesanzeiger](https://www.bundesanzeiger.de) | Available publications and financial statements; coverage depends on the period and applicable obligations |
| France | [Infogreffe](https://www.infogreffe.fr) | SIREN, Kbis extract, registered office and management |
| Italy | [Registro Imprese](https://www.registroimprese.it) | Registration details, REA, governing bodies and shareholdings where available |
| Switzerland | [Zefix](https://www.zefix.ch) | Official name and registered office |

The United Kingdom is a good example of why I do not draw conclusions solely from a registered address. Many entities use professional registered office services. This is not the same thing as an actual operational location. When reviewing financial statements, I consider the obligations applicable to the company type, its size and its reporting period.

### VIES, OpenCorporates and Creditsafe

[VIES](https://ec.europa.eu/taxation_customs/vies/) checks the validity of VAT numbers for intra-EU transactions. A negative result may require repeating the query or clarifying the registration status. It is not a creditworthiness assessment or confirmation of a contact person's authority.

[OpenCorporates](https://opencorporates.com) helps locate entities across multiple jurisdictions. I treat an aggregator match as an indication of which register I should consult. [Creditsafe](https://www.creditsafe.com) provides commercial reports and credit risk assessments; a score is the output of a model, not standalone evidence of dishonesty.

## Validation - sanctions screening

Sanctions screening addresses whether an entity or its owners may match entries on relevant sanctions lists. It is not simply a search for identical names. Jurisdiction, sanctions programme, entity identity and the scope of applicable restrictions all matter.

| Source | Role |
|---|---|
| [EU Sanctions Map](https://sanctionsmap.eu) | Sanctions programmes and links to legal acts |
| [EU FSF](https://webgate.ec.europa.eu/fsd/fsf) | EU financial sanctions list data |
| [UN](https://search.sanctions.un.org) | Consolidated UN sanctions list |
| [OFAC](https://sanctionssearch.ofac.treas.gov) | US sanctions lists, including SDN |
| [UK Sanctions List](https://www.gov.uk/government/publications/the-uk-sanctions-list) | UK sanctions designations |
| [Polish Ministry of Finance](https://www.gov.pl/web/finanse) | Information on sanctions in Poland; the applicable national list maintained by the Ministry of the Interior and Administration must also be checked |
| [OpenSanctions](https://www.opensanctions.org) | List aggregation and candidate matching |

I do not assume that the UN list replaces national lists or that checking one list is sufficient. Nor do I assume that settlement in US dollars alone establishes the applicability of all US sanctions. The scope of obligations requires assessment of the relevant rules and transaction circumstances.

### Exact match and fuzzy match

Fuzzy matching helps find names written in different alphabets, transliterated differently or containing spelling errors. It also introduces false positives. I compare available entity identifiers, jurisdictions, aliases and other identifying details relevant to resolving the match. Missing information is not a reason to dismiss an alert.

| Result | Next action |
|---|---|
| No match | Record screening scope and date, without guaranteeing the absence of sanctions |
| Potential match | Refer for manual verification |
| Excluded match | Document the specific contradiction |
| Confirmed designation | Escalate to the responsible function before proceeding |

Ownership and control may matter even if the company itself is not listed. A politically exposed person (PEP) is not synonymous with a sanctioned person. These are separate compliance issues. OSINT screening does not replace AML procedures or a formal legal assessment.

## Recon - mapping business relationships

Aggregators such as rejestr.io and Aleo accelerate the analysis of public corporate relationships. I verify their results against register documents. I care not only about whether a relationship existed, but also when it was valid.

```mermaid
graph LR
    A[Company A] -->|shared registered address| B[Company B]
    A -->|shareholder according to register| C[Company C]
    A -->|declared website| D[Domain A]
    B -->|declared website| E[Domain B]
```

This is a fictional map. Every edge requires a source, relationship type and date. I do not confuse current relationships with historical ones or ownership relationships with shared infrastructure.

A shared address belonging to a law firm or coworking space is usually a weak link. Shared governing bodies, registration dates and documented control may indicate stronger business relationships, but do not establish criminal activity. Street View helps assess claims concerning public business premises. I record the panorama date; a missing sign in an old photograph does not establish that the business does not operate there.

## Recon - the company's technical footprint

Infrastructure analysis answers different questions from KRS. I want to know whether the website has a history consistent with the company's claims, whether the domain matches official counterparty details and whether observed relationships have alternative explanations.

### RDAP and WHOIS

WHOIS and RDAP provide domain registration information. RDAP returns structured data, making preservation and comparison easier. Some fields may be redacted for privacy reasons. I do not treat this as a fraud indicator.

**Practical extension:** reading public registration data for a demonstration domain, without scanning infrastructure.

```bash
curl --fail --silent --show-error --location \
  'https://rdap.org/domain/example.com' > rdap.json
jq '{ldhName, status, events}' rdap.json
```

Registration, update and expiration events are not equivalent. A domain registration date does not tell me how long a company has existed. The domain may have been acquired after a rebrand, transferred or previously owned by another entity.

### Certificate Transparency and crt.sh

CT logs allow me to inspect publicly logged certificates. A certificate establishes a stage in the issuance process for a domain, not continuous website availability or the identity of the company operating it.

```bash
curl --fail --silent --show-error \
  'https://crt.sh/?q=example.com&output=json' > ct.json
jq -r '.[] | [.entry_timestamp, .not_before, .common_name] | @tsv' ct.json
```

`entry_timestamp` and `not_before` refer to different points in time. Results may contain duplicates and certificates covering multiple names. I do not equate the certificate issuer with the website operator.

### Wayback Machine and three timelines

The archive allows me to compare earlier website versions: offers, brand names, terms and conditions or contact details. The oldest copy I find indicates that the particular content existed no later than that point in time. It does not necessarily correspond to the website's creation date.

```bash
curl --fail --silent --show-error --get \
  'https://web.archive.org/cdx/search/cdx' \
  --data-urlencode 'url=example.com/' \
  --data-urlencode 'output=json' \
  --data-urlencode 'filter=statuscode:200' \
  --data-urlencode 'fl=timestamp,original,statuscode' \
  --data-urlencode 'limit=10'
```

I compare the company's registration date, domain registration date, earliest certificate found and archived copy. If the history does not match the claimed years of operation, I ask about previous domains or changes in legal structure. The absence of an archived capture does not prove that the website did not exist.

### urlscan.io, BuiltWith and SecurityTrails

| Tool | What it provides | Pitfall |
|---|---|---|
| urlscan.io | Browser requests, resources, redirects and website screenshots | Public submission of a URL may expose data |
| BuiltWith | Technologies, platforms and analytics identifiers | Shared vendors or copied code can create apparent relationships |
| SecurityTrails | Historical DNS data | Shared hosting or CDN infrastructure does not establish common ownership |

I begin with existing results. I do not submit URLs containing session tokens, customer data, internal hostnames or unique links from correspondence to public scanners. Running a scan means that external infrastructure may visit the address. Result visibility depends on service configuration.

### DNS as context, not a verdict

```bash
dig example.com A +short
dig example.com AAAA +short
dig example.com MX +short
dig example.com TXT +short
```

These commands read public DNS records. Mail records help me understand a domain's configuration, but do not themselves establish the authenticity of a received message. In an incident, I also examine original headers and message authentication results. A shared IP address may result from shared hosting, and an IP change may reflect a normal migration.

## Exploit - where trust in an offer breaks down

### Copied content and photographs

Fraud may involve genuine registration details copied from an existing company. I therefore check whether the offer and website are actually associated with the entity whose details I see.

I search for a distinctive sentence from the public offer in quotation marks. If I find similar content, I compare dates, context and the possibility of legitimate distribution of marketing material. I check product photographs and public corporate graphics with TinEye or another reverse image search engine. Yandex Images may return a different set of results. I do not need biometric identification of individuals to assess whether a graphic has been used in multiple offers.

A stock photograph may be used under a valid licence. Only when it is presented as depicting the company's own production facility or a particular product does it create a claim that needs verification. The date an image was indexed is not necessarily the date it was taken.

### Reviews and prices

Opineo, Trustpilot and Ceneo help compare ratings and prices. I look at the distribution of publication dates, repeated phrases, the proportion of reviews without written content and the company's responses to complaints. A sudden increase in ratings may result from a marketing campaign, so I do not treat it alone as evidence of purchased reviews.

When comparing prices, I make sure I am looking at the same product model, condition, availability, shipping costs and return conditions. A very low price may indicate risk, but it may also reflect a promotion or clearance sale.

## Exploit - four fraud patterns

| Pattern | What should attract attention | Response |
|---|---|---|
| Fake shop | Unusual price, inconsistent details, suspicious payment method | Independently verify the seller and purchase conditions |
| Supplier impersonation | Similar domain, copied signature, pressure | Contact through a known channel and analyse the message |
| Bank account change | New payment details on an invoice or in an email | Put the payment on hold and confirm the change |
| Fake investment | Guaranteed returns, urgency, contact via messaging apps | Check authorizations and regulatory warnings |

### Business Email Compromise (BEC)

In BEC, the sender exploits trust in an existing business relationship, often in the context of invoices, payments and changes to banking details. They may use a lookalike domain or a compromised legitimate account. Consequently, successful SPF, DKIM or DMARC checks do not rule out fraud originating from a compromised mailbox.

The most important control is independent verification of changes to payment details. I do not call the number supplied in the message announcing the change. I use a previously verified contact or the details in the contract. I record the person confirming the change, the time and the scope of confirmation. For higher-risk payments, I require additional approval in accordance with the organization's procedures.

### Warnings and scoring

The Polish Financial Supervision Authority (KNF) public warning list helps identify issues relating to financial market activity. It does not replace checking applicable authorizations and registers. Absence of a warning does not mean that an investment is authorized.

Google Safe Browsing and Scamadviser provide additional indicators. A new phishing website may not yet appear in threat databases. A legitimate new business may receive a low score because its domain has a short history. I do not treat any of these tools as a security certificate.

## Validation - assessing hypotheses and evidence

**Practical extension:** I use a simple matrix of observations, alternative explanations and next steps. This allows me to distinguish confidence from the impact on the business decision.

| Observation | Alternative hypothesis | Next step |
|---|---|---|
| Recently registered domain | Rebranding | Confirm it through the company's official channel |
| KRS details match | Impersonation of a real entity | Verify representation and the contact channel |
| Several companies share an address | Registered office service | Examine documents establishing business relationships |
| New bank account | Ordinary change of bank | Confirm independently and check the VAT register |
| Many similar reviews | Review collection campaign | Compare time periods and other sources |
| Name-based sanctions alert | Different entity with a similar name | Compare identifiers and escalate |

I do not arbitrarily add up points for red flags. Two sources copying the same record do not constitute two independent confirmations. One directly confirmed problem with payment authorization may outweigh ten weak reputational indicators.

## Mini-lab - should I accept a bank account change?

The following case is fictional. It contains no details of a real counterparty or live addresses of suspicious websites.

Alfa-Test has worked with a supplier for several years. It receives an invoice for PLN 48,250 and a message announcing a new bank account. The sender requests payment before the end of the day. The invoice displays the familiar supplier's name, but the contact domain differs from the one recorded in the contract.

Exercise data:

| Source | Simulated result |
|---|---|
| Register | Entity exists and is active |
| Contract | Contact in the `dostawca.example` domain |
| Email | Sender in the `dostawca-nowy.example` domain |
| RDAP | New domain was created six days ago |
| Archive | No archived copies of the new website |
| VAT register | New bank account requires clarification |
| Telephone confirmation | Supplier does not confirm the change |

I first formulate hypotheses: an authorized change, an administrative error or impersonation. Next, I preserve the message, compare documents and contact the supplier through a previously verified channel. In this simulation, the lack of confirmation means that the payment should not proceed. I do not need to establish the perpetrator's identity to prevent a loss.

Example record of findings:

```yaml
case_id: LAB-FRAUD-001
fictional: true
question: "Was the bank account change authorized?"
status: hold_payment
observations:
  - id: E01
    source: "original message"
    finding: "sender domain differs from the domain in the contract"
    confidence: high
  - id: E02
    source: "contact with supplier through a known channel"
    finding: "bank account change not confirmed"
    confidence: high
conclusion: "Authorization of the change has not been confirmed. Escalate suspected BEC."
next_action: "Preserve evidence and refer to the IR team"
```

I can extend the exercise with a scenario in which the supplier confirms a legitimate domain change. I must then update my hypothesis and still verify the account itself. This tests resistance to confirmation bias: I am not trying to prove fraud at all costs.

## Fix - preserving evidence and reporting

When fraud is suspected, I first reduce the possibility of further losses. If a transfer has already been made, I do not wait for the OSINT investigation to finish: I contact the bank and initiate the appropriate incident response procedure. Stopping or recovering funds is not guaranteed.

I preserve the original email with its headers (for example, as an EML file), the invoice, transaction details, URLs, timestamps, screenshots and register responses. I store material in a controlled location with restricted access. A screenshot of a message does not replace the original.

**Practical extension:** I can verify the integrity of locally preserved files using SHA-256.

```bash
# macOS: run in the directory containing evidence copies
shasum -a 256 podejrzana-wiadomosc.eml faktura.pdf > SHA256SUMS.txt
shasum -a 256 -c SHA256SUMS.txt
```

A hash allows me to detect subsequent changes to a file relative to the recorded digest. It does not itself establish the truth of the contents or the acquisition time. I separately record the source, UTC timestamp and person responsible for preserving the evidence.

### Where to report?

| Channel | Application |
|---|---|
| [CERT Polska](https://incydent.cert.pl) | Phishing, suspicious messages and cybersecurity incidents |
| Bank and Police | Suspected crime, unauthorized or fraudulent payment |
| [KNF](https://www.knf.gov.pl) | Suspected unauthorized activity in the financial market |
| [UOKiK](https://uokik.gov.pl) | Practices that may infringe collective consumer interests |
| [Dyżurnet.pl](https://dyzurnet.pl) | Illegal online content within the team's remit; I report ordinary phishing to CERT Polska |
| [FTC](https://reportfraud.ftc.gov) | Reports of consumer fraud connected with the US |
| UK fraud reporting portal | UK-related cases; I check official police websites for the current reporting channel |
| [IC3](https://www.ic3.gov) | Internet crime, particularly cases with a US connection |

A report to a foreign portal does not replace notifying the competent authorities in Poland. I do not publish full invoices, account numbers or personal data in public posts. In a report, I distinguish facts from suspicions and include evidence appropriate to the remit of the reporting channel.

## Fix - reporting to the decision-maker

A report should contain the objective, scope, unambiguous entity identifier, sources and dates, observations, contradictions, limitations and recommended actions. When assessing an ICT supplier, OSINT findings are one component of the risk assessment, not a complete security or regulatory compliance audit.

| Field | Fictional example |
|---|---|
| Objective | Verify authorization of new payment details |
| Finding | The change was not confirmed by the counterparty |
| Evidence | E01, E02, original invoice |
| Limitation | No access to supplier mailbox logs |
| Risk | Potential financial loss due to BEC |
| Recommendation | Hold payment and escalate to IR and Finance |

I do not conclude a report with the statement that a company is safe. I prefer to state that, within a defined scope and as of a particular date, a specified discrepancy was not identified or that the required checks were completed. This describes the actual state of knowledge more precisely.

## Lessons learned

- Genuine registration details can be used in a fraudulent offer.
- Tax status is not a measure of honesty or transaction authorization.
- A sanctions match requires resolution of identity and the scope of restrictions.
- A shared address, IP address or technology provider does not establish common ownership.
- The history of a domain is the history of that domain, not of the entire company.
- Absence from a warning database does not establish the absence of a threat.
- The most effective response to an unconfirmed bank account change may be simply holding the payment and contacting the supplier through a known channel.

## Mini-checklist

- [ ] I defined the decision the analysis is intended to support.
- [ ] I established the full legal name and jurisdiction.
- [ ] I verified the entity's identifiers.
- [ ] I checked its status in CEIDG, KRS or the relevant register.
- [ ] I checked the rules of representation.
- [ ] I compared current details with historical entries.
- [ ] I checked available beneficial ownership information where applicable.
- [ ] I verified VAT status and the bank account where applicable.
- [ ] I checked VIES for the relevant intra-EU transaction.
- [ ] I checked additional registers appropriate to the business activities.
- [ ] I established the appropriate scope of sanctions screening.
- [ ] I documented the resolution of potential matches.
- [ ] I verified significant relationships against primary sources.
- [ ] I recorded the dates of the data and panoramas analysed.
- [ ] I checked public domain history using RDAP or WHOIS.
- [ ] I compared certificates and archived copies.
- [ ] I did not treat shared infrastructure as proof of ownership.
- [ ] I checked the consistency of public offers, prices and graphics.
- [ ] I assessed review patterns rather than just average ratings.
- [ ] I checked relevant regulatory warnings and threat databases.
- [ ] I confirmed any bank account change through an independent channel.
- [ ] I preserved original material and its integrity.
- [ ] I separated observations from hypotheses and conclusions.
- [ ] I recorded limitations, alternative explanations and confidence levels.
- [ ] I defined the decision, the owner of subsequent actions and any need for escalation.

## Documentation and tools

Entry points to registers and tools whose usefulness depends on the objective of the analysis. Availability, data coverage and terms of use may change.

| Area | Links |
|---|---|
| Poland | [CEIDG](https://aplikacja.ceidg.gov.pl/CEIDG/CEIDG.Public.UI/Search.aspx), [PRS](https://prs.ms.gov.pl), [CRBR](https://crbr.podatki.gov.pl), [VAT](https://www.podatki.gov.pl/wykaz-podatnikow-vat-wyszukiwarka/), [REGON](https://wyszukiwarkaregon.stat.gov.pl), [BDO](https://bdo.mos.gov.pl), [Register of pledges](https://www.gov.pl/web/sprawiedliwosc/rejestr-zastawow) |
| Relationships | [rejestr.io](https://rejestr.io), [Aleo](https://aleo.com), [Google Maps](https://www.google.com/maps) |
| Infrastructure | [RDAP](https://rdap.org), [who.is](https://who.is), [crt.sh](https://crt.sh), [Wayback Machine](https://web.archive.org), [urlscan.io](https://urlscan.io), [BuiltWith](https://builtwith.com), [SecurityTrails](https://securitytrails.com) |
| Images and reputation | [TinEye](https://tineye.com), [Yandex Images](https://yandex.com/images), [Opineo](https://www.opineo.pl), [Ceneo](https://www.ceneo.pl), [Trustpilot](https://pl.trustpilot.com), [Scamadviser](https://www.scamadviser.com), [Google Safe Browsing](https://transparencyreport.google.com/safe-browsing/search) |

## Mental model

I am not looking for a single website that will tell me whether a counterparty is honest. I am looking for a set of independent sources that answer specific questions, and I assess whether those answers are sufficient to make a decision. If they are not, I put the action on hold or refer the case to the appropriate person.

**A good antifraud analyst does not need to know everything about a fraudster. They need to know enough to avoid mistaking a convincing story for an authorized transaction.**

---
id: osint-2026-foundations
title: "OSINT Without Guesswork - From the First Lead to a Verified Finding"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags: ["osint", "reconnaissance", "intelligence-cycle", "search-operators", "wayback-machine", "cdx", "exiftool", "metadata", "ach", "opsec", "verification", "digital-evidence", "cti", "fraud", "cognitive-bias"]
difficulty: beginner
shortDescription: "Practical foundations of open-source intelligence: planning, competing hypotheses, search engines, web archives, tool evaluation, information verification, and evidence documentation."
updatedAt: "2026-12-02"
---

# OSINT Without Guesswork - From the First Lead to a Verified Finding

## Why I Am Writing This Note

Imagine receiving a message from a housing cooperative. Starting next month, I am supposed to transfer my rent to a different bank account. The document looks familiar, has the correct letterhead, and carries the chairman's signature. I even find the name of a former employee in the PDF metadata.

I have a name. I have a document. I might even have a motive. Have I just solved the case?

No. I have found the first explanation that looks convincing. Worse, if I begin treating that explanation as true, every subsequent piece of information will pass through the filter of my own assumptions.

I want to conduct an investigation in a way that lets me explain not only my answer, but where it came from, what could invalidate it, and where my knowledge ends.

This note is based on Tomasz Turba's **Narzędziownik OSINT 3.0 Revolutions – Introduction to OSINT** (November 3, 2026). Examples and templates are intended for independent learning.

**My mental model: a search engine provides leads; an analyst provides an answer and the reasoning that makes it defensible.**

---

# Data Is Not Intelligence Yet

Open-source intelligence, or OSINT, turns publicly available information into knowledge that addresses a specific requirement for a particular audience at the right time. Public availability does not necessarily mean free of charge: some commercial datasets and registers require payment or have conditions of access.

If I download one hundred documents but cannot answer the question that motivated their collection, I have collected data without necessarily producing intelligence.

The 2001 NATO OSINT Handbook distinguishes four levels of information processing:

```text
OSD       raw document, post, photograph
  |
  v
OSIF      organized information
  |
  v
OSINT     analysis answering a specific question
  |
  v
OSINT-V   finding verified by another source or method
```

A domain registration date is data. A list of dates from a registry and an archive is organized information. An assessment of the interval during which a website went live answers an intelligence requirement. Additional independent corroboration increases the reliability of that finding.

I also distinguish the usefulness of information from its freshness. An answer delivered after a decision has already been made may have historical value without fulfilling the original task.

## Intelligence Disciplines

| Discipline | Type of source | Publicly available example |
| --- | --- | --- |
| HUMINT | Human sources | Published interview |
| SIGINT | Signals | Public AIS and ADS-B data |
| IMINT / GEOINT | Imagery and spatial information | Maps, satellite imagery |
| FININT | Financial information | Corporate registers, public blockchains |
| SOCMINT | Social media | Public announcements and posts |
| CTI | Cyber threat information | Campaign reports, domains, certificates |

These boundaries are not rigid. One investigation may involve several disciplines. In a SOC, I might begin with a domain from a phishing alert and finish by assessing whether public reports associate it with a known campaign. In fraud prevention, the question might concern the authenticity of an announcement or the existence of a business partner.

Open-source intelligence predates the internet: BBC radio monitoring from 1939, the US FBMS from 1941, the Open Source Center in 2005, and subsequent Bellingcat investigations. Information channels change; the need to assess information remains.

---

# The Intelligence Cycle - I Do Not Start With a Tool

```text
QUESTION / DECISION
        |
        v
     DIRECTION
        |
        v
     COLLECTION
        |
        v
     PROCESSING
        |
        v
      ANALYSIS
        |
        v
   DISSEMINATION
        |
        +---- new questions ----> DIRECTION
```

The intelligence cycle consists of five stages. Direction establishes the audience, requirement, and deadline. Collection selects sources. Processing organizes, translates, and preserves material. Analysis evaluates hypotheses and uncertainty. Dissemination delivers findings in a useful form.

If a new question emerges during analysis, I return to planning. That does not automatically mean expanding the scope of the whole investigation.

## A Task Card Before the First Click

Instead of asking for everything about a company, I prefer a question such as: did the company operate at its declared business address before 2024? The second question has a time boundary and identifiable sources that might resolve it.

Here is a task card for the fictional housing cooperative case:

```yaml
case_id: ZORZA-01
recipient: cooperative_board
decision: whether_to_warn_residents
question: is_the_bank_account_change_notice_authentic
inputs:
  - suspicious_notice.pdf
  - sender_domain
hypotheses:
  H1: a_former_employee_prepared_the_document
  H2: someone_reused_a_public_template
  H3: the_notice_is_authentic
scope: public_sources_without_contacting_the_sender
sources: [metadata, public_documents, archives, official_notices]
time_budget_minutes: 120
stop_when: answer_with_confidence_or_budget_exhausted
output: facts_inferences_hypotheses_gaps
```

A useful question is specific, testable, time-bound, relevant to a decision, and proportionate to the requirement. A hypothesis must be falsifiable. I do not omit the ordinary possibility that a document is genuine merely because I suspect fraud.

I stop when I have a sufficient answer, further sources no longer affect the assessment, the budget runs out, or the remaining actions exceed the scope. An inconclusive result accompanied by a record of sources checked is a valid outcome.

## Choosing Sources According to the Question

| Starting point | First sources |
| --- | --- |
| Company | Registers, official announcements, archives |
| Domain | Domain registry, archives, public technical databases |
| Document | Metadata, search engines, archived versions |
| Event | Original publication, archives, independent reporting |
| Photograph of a public object | Original publication, maps, public photographs |

I do not need to use every possible source. Each pivot should answer a specific question or help distinguish between hypotheses.

---

# Passive, Semi-Passive, and Active Reconnaissance

Not running a port scanner does not necessarily mean that I leave no traces.

| Action | Who may observe the request | Working classification |
| --- | --- | --- |
| Search engine or archive | Service provider | Passive |
| WHOIS / crt.sh | Registry or database operator | Passive relative to the target |
| Query to an AI service | AI provider | Passive relative to target, with disclosure risk |
| Downloading a PDF from the organization | Organization's server | Semi-passive |
| Port or directory scanning | Target system | Active |
| Contacting a person | Recipient | Active |

This distinction can be related to PTES and the MITRE ATT&CK Reconnaissance tactic (TA0043), including T1593, T1596, T1594, and T1595. This is a behavioral classification, not an automatic determination of legality.

Passivity is relative to the target; it is not a guarantee of anonymity. Even when the organization receives none of my traffic, a search provider may know my query. I separate research browser profiles and avoid sending confidential investigative context to arbitrary online services.

## Availability Does Not Equal Unrestricted Use

I separate three questions: can I obtain the information, do I have a basis for processing it, and do I actually need it for this task? Relevant legal provisions include GDPR Articles 6, 9, and 14, and Articles 267 and 190a of the Polish Criminal Code as relevant areas. Public availability does not by itself remove GDPR obligations. The Bisnode and Clearview AI examples illustrate the difference between obtaining information and lawfully processing it at scale. US scraping decisions do not resolve obligations under EU law.

I treat this as the risk map presented during the November session, not independently updated legal advice.

The opening examples also demonstrate that photographs can disclose information beyond their intended subject and that public fitness activities can expose sensitive context. That is a useful reason to minimize what I publish and to incorporate OPSEC into my methodology.

---

# Search Engines - A Way to Ask Better Questions

Search results depend on the index, language, location, settings, and time. An AI summary is not a substitute for the underlying page. I record the actual query and its date, not just a result URL.

The following examples reflect search operator documentation and behavior as of November 2, 2026. I do not assume every operator will behave identically in the future.

| Operator | Example | Purpose |
| --- | --- | --- |
| `"phrase"` | `"rejestr umów"` | Phrase matching, potentially including page metadata |
| `site:` | `site:gov.pl` | Domain or URL prefix restriction |
| `-` | `"cyberbezpieczeństwo" -szkolenie` | Exclusion |
| `filetype:` | `filetype:pdf` | Document type |
| `before:` | `before:2025-01-01` | Date restriction according to the index |
| `after:` | `after:2024-01-01` | Date restriction according to the index |
| `after:` + `before:` | `after:2024-01-01 before:2025-01-01` | Date interval |

I treat `intitle:`, `inurl:`, `intext:`, `OR`, `*`, and `AROUND(n)` as less predictable operators. I test them against known results. Quotation marks do not guarantee character-for-character identity, and an indexed date is not necessarily a document creation date.

## Building a Query Incrementally

```text
"Ogłoszenie Zarządu"
site:smzorza.example "Ogłoszenie Zarządu"
site:smzorza.example filetype:pdf "Ogłoszenie Zarządu"
site:smzorza.example filetype:pdf "Ogłoszenie Zarządu" before:2020-01-01
```

The `.example` domain is fictional. These queries illustrate the method rather than locating a real cooperative. Each step adds one restriction. If the results disappear, I can identify which restriction was too narrow.

For Polish terms, I consider inflected forms, diacritics, organization abbreviations, and historical names. For document identifiers, I try variants with and without spaces. Transliteration between writing systems creates similar issues.

## Search Indexes Are Not Identical

Google, Bing, Yandex, Brave, Mojeek, and Marginalia have different indexes. DuckDuckGo, Kagi, and Startpage can depend on other providers to varying degrees. Two interfaces using the same index do not necessarily provide independent information.

Google's classic results and verbatim modes (`udm=14` and `tbs=li:1`) help control search behavior but do not guarantee completeness or full reproducibility.

Old guides mention `cache:`, `related:`, and the `num=100` parameter. Their behavior has changed or they have been discontinued. Bing Search API has also been discontinued. I avoid building a workflow around a single provider.

## Documents and Official Sources

```text
site:gov.pl filetype:pdf "plan zamówień publicznych"
site:gov.pl filetype:pdf "cyberbezpieczeństwa"
site:uodo.gov.pl filetype:pdf "decyzja" "kara"
site:gov.pl/attachment "sprawozdanie"
```

A URL without an extension does not determine the file format. `robots.txt` is not access control. Approximate result counts are not inventories of every existing document.

When an official API exists, I prefer structured JSON to parsing visual page layouts. Here are example queries using curl's URL encoding:

```bash
curl -G 'https://api.dane.gov.pl/1.4/search' \
  --data-urlencode 'q=cyberbezpieczeństwo' --data 'per_page=3'
curl -G 'https://api.sejm.gov.pl/eli/acts/search' \
  --data-urlencode 'title=cyberbezpieczeństwa' --data 'limit=3'
```

Polish BIP registers, ELI, Monitor Polski, and Dziennik Ustaw offer different entry points into official documents. I have not executed these queries as part of writing this note.

---

# Metadata - A Recorded Field, Not an Author's Identity

```bash
exiftool -a -G1 suspicious_notice.pdf
pdfinfo suspicious_notice.pdf
```

`-a` includes duplicate tags and `-G1` displays metadata groups. I compare author, title, software, creation, and modification fields with another document. I analyze a working copy while preserving the original.

Metadata is editable. It may originate from a template, application preferences, or an earlier document version. The Author field does not prove who wrote the current content. A creation timestamp may reflect a workstation clock rather than the moment of publication.

Similar limitations apply to image clone detection, error level analysis (ELA), and luminance analysis. Repetitive patterns, recompression, and processing can produce anomalies without deliberate forgery. A visualization is a lead to evaluate, not a verdict.

---

# Web Archives - The Internet Has a History, Not a Complete Memory

| Archive | Collection method / use |
| --- | --- |
| Wayback Machine | Crawled and on-demand captures, calendar, Changes, URLs, CDX |
| Common Crawl | Sampled web crawl, raw WARC files |
| Arquivo.pt | Search within archived page content |
| archive.today | On-demand captures, additional integrity verification needed |
| Ghostarchive | On-demand captures, including some video material |

Archives differ in coverage, availability, and collection methods. As of November 2026, Memento TimeTravel had been discontinued, while MemGator remained a self-hosted alternative. Service status should be checked before use.

An absent capture does not prove an absent website. A crawler may never have visited the URL, may have encountered a redirect or block, or may not have saved dependent resources. The first capture says when an archive observed a page, not when someone created it.

## CDX API - Working With Capture Indexes

```bash
curl -G 'https://web.archive.org/cdx/search/cdx' \
  --data-urlencode 'url=sekurak.pl' \
  --data 'output=json' --data 'limit=10' \
  --data 'fl=timestamp,original,statuscode,digest'
```

| Parameter | Meaning |
| --- | --- |
| `url` | Address or pattern |
| `from`, `to` | Timestamp interval |
| `filter` | Field filter, such as HTTP status |
| `collapse=digest` | Collapse adjacent records with matching digests |
| `collapse=timestamp:4` | Group adjacent records by year |
| `fl` | Select output columns |
| `limit` | Restrict response size |

For captures within a particular period:

```bash
curl -G 'https://web.archive.org/cdx/search/cdx' \
  --data-urlencode 'url=sekurak.pl' \
  --data 'from=2012' --data 'to=2013' \
  --data 'filter=statuscode:200' --data 'collapse=digest' \
  --data 'fl=timestamp,original,statuscode,digest' --data 'output=json'
```

Filtering for status 200 is useful when looking for content, but it may hide redirect history. I do not apply it automatically to every investigation. HTTP 429, 503, and 504 indicate request or availability problems, not the absence of archived material. I bound query size and retries.

The `id_` replay modifier provides a representation without the standard Wayback toolbar. The CDX digest describes archived content; my own SHA-256 identifies the exact file I preserved. They are not interchangeable identifiers.

## An Archive Can Become a Dataset

A historical analysis reconstructed a historical count from fifteen captures of the NewsGuard AI Tracking Center: 138 websites in June 2023 and 3,749 in November 2026. The category definition changed during this period. I cannot interpret the entire increase as growth in an unchanged phenomenon without checking the methodology.

---

# Tools Accelerate a Method; They Do Not Replace It

Directories such as OSINT Framework, Bellingcat Toolkit, IntelTechniques, Awesome OSINT, and Cyber Detective help discover tools. I choose tools according to the task, not their number of GitHub stars.

| Type | Examples | What I check |
| --- | --- | --- |
| Browser | SingleFile, archives | Extension permissions, capture quality |
| Online service | Registers, crt.sh, search engines | Query disclosure, limits, terms |
| CLI | ExifTool, WHOIS, custom scripts | Version, dependencies, input and output |

Before using a tool, I ask whether it is maintained, how much it costs, what it requires, what it sends, how accurately it performs, and what legal or licensing restrictions apply. I need to remember why stars, a recent push, or a README update do not prove maintenance of functional code, using twint, SpiderFoot, and Photon as examples. Prices for Maltego, Hunchly, Shodan, and other services reflect a November 2 snapshot, not current offers.

ExifTool can read a local file without uploading it. Network tools and aggregators may expose requests to providers and third-party platforms. Before automating a method, I inspect documentation and data flows.

I test tools against a controlled case whose answer I know. I compare hits, omissions, and false positives against a manual method, recording the version, parameters, and elapsed time. A tool whose output I cannot verify does not become the foundation of my finding.

---

# Verification - Three Links Are Not Three Sources

```text
                  ORIGINAL PUBLICATION
                   /        |        \
                  A         B         C

       three addresses, one origin of information
```

I look for the earliest publication, its author, its date, and how the author obtained the information. Independence means a different origin of evidence, not a different URL.

One example is Arma 3 gameplay circulated as authentic military footage. Locating an earlier version changes how I interpret the clip; its popularity does not constitute evidence. Another example concerns damage to a house in Wyryki, where initial reporting differed from a later prosecutorial assessment. I do not promote the first headline to established fact.

## A Chatbot Is Not a Verifier

A model can organize notes, suggest alternative hypotheses, or translate text. It cannot replace checking that a referenced source exists and actually supports the statement. Models can attribute images to the wrong events, while generative enhancement can change the original material. A generated detail is not recovered evidence.

## Cognitive Biases

| Trap | What I do instead |
| --- | --- |
| Confirmation bias | Look for evidence that contradicts my explanation |
| Anchoring | Record alternatives before evaluating the first lead |
| Availability bias | Do not equate ease of discovery with importance |
| Mirror imaging | Do not assume others share my motivations |
| Satisficing | Check whether the first fitting explanation is the only one |
| Echo | Determine the common origin of repeated claims |

Misidentification in high-profile events can have real consequences, as illustrated by the online mistake during the 2013 Boston investigation. Similar appearances, matching names, and confident language are not sufficient evidence of identity.

---

# ACH - Analysis of Competing Hypotheses

Analysis of Competing Hypotheses is a method described by R. J. Heuer. It changes the direction of my thinking. Rather than counting how many observations fit my favorite explanation, I look for evidence that distinguishes between competing explanations.

```text
HYPOTHESES H1 / H2 / H3
          |
          v
      EVIDENCE MATRIX
          |
          v
    SEARCH FOR CONFLICTS
          |
          v
     SENSITIVITY CHECK
          |
          v
 CONCLUSION + GAPS + CHANGE CONDITIONS
```

The eight steps of ACH are to identify hypotheses, list evidence including justified absences, construct a matrix, reduce the weight of non-diagnostic evidence, seek contradictions, test dependence on individual evidence, report alternatives, and identify what would change the assessment.

This is not a mechanical scoring exercise. Evidence differs in quality and may share a common source. Missing expected evidence is meaningful only if it was reasonable to expect and possible to detect it.

## The Admiralty System

| Code | Source reliability | Code | Information credibility |
| --- | --- | --- | --- |
| A | Completely reliable | 1 | Independently confirmed |
| B | Usually reliable | 2 | Probably true |
| C | Fairly reliable | 3 | Possibly true |
| D | Usually unreliable | 4 | Doubtful |
| E | Unreliable | 5 | Improbable |
| F | Cannot be assessed | 6 | Cannot be assessed |

A2 and F2 represent different situations despite their identical information scores. A new source without a track record is not automatically unreliable; it may be unassessable.

## Probability Versus Confidence

The PHIA probability yardstick standardizes the language of probability: remote chance 0–5%, highly unlikely 10–20%, unlikely 25–35%, realistic possibility 40–50%, likely 55–75%, highly likely 80–90%, and almost certain 95–100%. The gaps are intentional. This is a vocabulary for communicating assessments, not a formula for converting link counts into probabilities.

Confidence (low, moderate, high) describes the quality of the basis for my judgment. I may assess a hypothesis as likely with low confidence when the underlying material is limited. I avoid pretending to have statistical precision I do not possess.

---

# Documentation - Evidence Should Survive the Disappearance of a Page

The Berkeley Protocol emphasizes preserving URLs, HTML, full-page screenshots, and a hash at acquisition. In practice, I record timestamps in UTC and keep my clock synchronized.

```text
SOURCE -> ACQUISITION -> ORIGINAL COPY + SHA-256
                              |
                              v
                           UTC LOG
                              |
                              v
                       WORKING COPY ANALYSIS
                              |
                              v
                       REPORT WITH EVIDENCE ID
```

An example project layout:

```text
case-001/
  task.yaml
  originals/
  working/
  screenshots/
  evidence.jsonl
  hashes.sha256
  report.md
```

Computing and checking a hash locally on macOS:

```bash
shasum -a 256 originals/notice.pdf > hashes.sha256
shasum -a 256 -c hashes.sha256
```

SHA-256 helps detect changes to a preserved file. It does not by itself authenticate the author or establish the truth of the content. I retain the full hash and use shortened representations only for presentation.

An example record (template, not actual evidence):

```json
{"id":"E01","requested_url":"https://example.org/notice.pdf","final_url":"https://example.org/notice.pdf","acquired_utc":"2026-12-02T10:00:00Z","tool":"browser","http_status":200,"sha256":"<full-computed-hash>","path":"originals/notice.pdf","observation":"Document retrieved","collector":"analyst"}
```

I also record tool versions, discovery context, redirects, and errors. Public archiving is not always appropriate when it could expose investigative context.

## Time - Different Clocks, Different Meanings

| Source | Meaning of the timestamp |
| --- | --- |
| PDF CreateDate | Declared creation time of a file |
| Wayback timestamp | UTC capture time |
| WordPress date/date_gmt | Publication date assigned in the CMS |
| WHOIS created | Domain registration record date |
| HTTP Date | Server response time |

I do not assign a time zone to a value that does not contain one without checking the relevant documentation. In a report, I distinguish event time, publication time, archive time, and acquisition time.

---

# Case Study - The Notice That Looked Authentic

Consider a fictional fraud investigation. Zorza housing cooperative receives a report about a bank account change notice. The notice creates urgency, omits a telephone number, and uses an unfamiliar contact domain. These are warning signs, not a conclusion.

File metadata refers to a former employee, Word 2016, and October 28, 2026. An archived template from 2019 contains the same author and title. The signature belongs to a chairman who no longer holds that position. The same fictional account number appears in a notice concerning another cooperative.

| Evidence | H1: former employee | H2: reused public template | H3: genuine notice |
| --- | --- | --- | --- |
| Author metadata | Consistent | Consistent | Consistent |
| Old public template | Neutral | Consistent | Consistent |
| Outdated signature | Consistent | Consistent | Inconsistent |
| Unfamiliar contact domain | Consistent | Consistent | Inconsistent |
| Same account in another notice | Weakens simple H1 explanation | Consistent | Inconsistent |

The central lesson is that the metadata does not distinguish between hypotheses. Public availability of the template undermines attribution, while the shared account supports a broader campaign hypothesis. It does not logically exclude every possible involvement by the former employee.

The available evidence supports high confidence that the notice did not originate from the cooperative and moderate confidence in a campaign affecting several housing estates. The perpetrator's identity remains unknown. The fictional account number in the exercise has an invalid checksum; a valid checksum for a real account would not prove ownership.

I separate four types of statement:

- **Fact:** the archived document contains the same author field.
- **Inference:** the document probably reuses a public template.
- **Hypothesis:** the notice is part of a broader campaign.
- **Gap:** the person responsible for creating the notice has not been established.

---

# Case Study - When Did Sekurak Actually Go Live?

When did a website actually go live? This question cannot be answered using a single timestamp. The following observations come from an analysis by Tomasz Turba in November 2026.

| Date | Source | Finding |
| --- | --- | --- |
| 2012-11-05 | WHOIS | Domain registration |
| 2012-12-30 06:36 UTC | Wayback | Hosting placeholder |
| 2013-01-28 21:10 UTC | WordPress | Declared date of the oldest API-listed post |
| 2013-01-30 18:38 UTC | Wayback | Placeholder remains, matching digest |
| 2013-02-05 04:44 UTC | Wayback | Operational site with posts |

```text
domain registration ---- placeholder ---- placeholder | ??? | operational site
                                                      ^     ^
                                               Jan 30 18:38 Feb 5 04:44 UTC
```

The interval between the last placeholder and the first operational-site capture is the documented transition interval visible in the archive. It does not establish an exact date, rule out earlier temporary availability, or rule out publication under another name. The oldest post timestamp is a CMS declaration; it may predate the public launch.

A query to the public WordPress API contacts the organization's server directly, unlike a CDX query. The sources represent different observation methods, although archive content and CMS records may share a common origin. This matters when assessing independence.

An example report statement:

**Finding:** the observed transition from the placeholder to the operational website occurred between January 30 and February 5, 2013. **Confidence:** high in the archived observations, subject to limitations regarding the exact moment of public launch. **Gaps:** no continuous captures and no examination of earlier publication under a different name.

---

# Practical Exercise - The History of My Own Website

I select my own domain or a public website whose history I can investigate without collecting personal information. My question: when does the first version containing meaningful content appear in available archives?

1. Prepare a task card and at least two competing hypotheses.
2. Check the domain registration date, if available.
3. Retrieve the earliest CDX records and compare digests.
4. Identify the last placeholder and first meaningful content capture.
5. Compare another public source, such as an official launch announcement.
6. Preserve copies, URLs, UTC acquisition timestamps, and full SHA-256 hashes.
7. Write a finding with confidence and remaining gaps.

The exercise is not complete when I find the oldest date. It is complete when I can explain what that date means and what it does not prove.

---

# Common Pitfalls

- Collecting information without an intelligence requirement or audience.
- Treating a metadata author field as proof of authorship.
- Promoting the first plausible hypothesis to a fact.
- Treating approximate search counts as complete inventories.
- Confusing registration, publication, and archival timestamps.
- Inferring nonexistence from the absence of a capture.
- Counting republished claims as independent corroboration.
- Depending on discontinued operators or unmaintained tools.
- Exposing investigative context to external services.
- Treating generative enhancement as recovered evidence.
- Saving only a link without a copy, timestamp, or integrity record.
- Presenting missing information as a definitive conclusion.

# Good Practices I Want to Keep

- Establish the question, recipient, scope, and stop conditions first.
- Maintain at least two competing hypotheses.
- Understand the manual method before automating it.
- Test tools against known cases and record their versions.
- Check the origin of information rather than its popularity.
- Separate facts, inferences, hypotheses, and gaps.
- Evaluate source reliability, information credibility, and analytical confidence separately.
- Preserve originals, UTC timestamps, SHA-256 hashes, and acquisition context.
- Minimize data collection and choose contact points deliberately.
- Identify what new information would change my assessment.

# My Mental Shortcut

```text
WHAT AM I ASKING?
  -> What could resolve the question?
  -> What other explanation fits?
  -> Where did the information come from?
  -> What could invalidate it?
  -> Can someone reproduce my reasoning?
  -> What do I still not know?
```

# One Sentence I Want to Remember

**Good OSINT is not about finding information that fits my theory; it is about building an answer that survives an attempt to prove it wrong.**

---

## Sources and Further Learning

- Tomasz Turba, Narzędziownik OSINT 3.0 Revolutions, session 1/12, November 3, 2026, Securitum.
- [Narzędziownik OSINT](https://osint.sekurak.pl/)
- [MITRE ATT&CK – Reconnaissance](https://attack.mitre.org/tactics/TA0043/)
- [Wayback Machine](https://web.archive.org/)
- [Common Crawl](https://commoncrawl.org/)
- [ExifTool](https://exiftool.org/)
- [Bellingcat Toolkit](https://bellingcat.gitbook.io/toolkit)
- R. J. Heuer, Psychology of Intelligence Analysis, 1999; Berkeley Protocol on Digital Open Source Investigations; NATO OSINT Handbook (2001).

Historical data and service status reflect November 2026. Check operator availability, limits, and prices before use. Commands and templates are educational examples, not records of tests I performed.

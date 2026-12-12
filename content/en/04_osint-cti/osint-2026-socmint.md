---
id: osint-2026-socmint
title: "SOCMINT - social media analysis, timelines and detection of coordinated activity"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "socmint",
    "social-media",
    "disinformation",
    "fact-checking",
    "digital-evidence",
    "source-validation",
    "chronolocation",
    "timeline",
    "snowflake",
    "utc",
    "timezone",
    "twitter",
    "facebook",
    "instagram",
    "threads",
    "tiktok",
    "telegram",
    "discord",
    "youtube",
    "reddit",
    "bluesky",
    "mastodon",
    "whopostedwhat",
    "graph-tips",
    "intelligence-x",
    "tweetedat",
    "unfurl",
    "instaloader",
    "osintgram",
    "social-blade",
    "exolyt",
    "tgstat",
    "youtube-data-tools",
    "mw-metadata",
    "arctic-shift",
    "wayback-machine",
    "cdx",
    "singlefile",
    "archivebox",
    "auto-archiver",
    "yt-dlp",
    "gallery-dl",
    "sha256",
    "phash",
    "pdq",
    "jaccard",
    "minhash",
    "coordination",
    "cib",
    "fimi",
    "coortweet",
    "qut-toolkit",
    "network-analysis",
    "gephi",
    "bot-detection",
    "false-positives",
    "changedetection-io",
    "rss-bridge",
    "api",
    "opsec",
    "python",
    "dsa",
    "privacy",
  ]
difficulty: intermediate
shortDescription: "A practical SOCMINT methodology: discovering public content, reconstructing timestamps from identifiers, archiving evidence, analysing relationships and coordination, and testing hypotheses about automation and campaign origins."
updatedAt: "2026-12-12"
---

# SOCMINT - social media analysis, timelines and detection of coordinated activity

## Why I write this note

Imagine receiving a video through a messaging app that supposedly shows water contamination in a city. A dozen accounts share the same warning, and a local channel already has thousands of views. Is the material genuine? Are the accounts working together? Is a single operator behind everything?

These are three separate questions. I may be able to prove that the video is several years old without knowing who changed its caption. I may detect a recurring publication pattern without having grounds to call the accounts bots.

I understand SOCMINT (Social Media Intelligence) as a structured process of collecting, preserving and interpreting information from social media. I am interested not only in the content of an individual post but also in its context, revision history, relationships with other posts and the way it spreads.

Unlike a static document, a post may be edited or deleted while I am still analysing it. Engagement counters change, account names are not permanent, and search engines reveal only a fraction of reality. That is why my first step after discovering relevant material is to preserve it.

## Mindset

### SOCMINT versus traditional OSINT

| Area             | Traditional OSINT            | SOCMINT                                                       |
| ---------------- | ---------------------------- | ------------------------------------------------------------- |
| Unit of analysis | Document, register, website  | Post, account, comment, relationship                          |
| Lifespan         | Often years                  | Sometimes hours or minutes                                    |
| Access           | Indexes and public registers | Algorithms, authentication, APIs, regional restrictions       |
| Authorship       | Document publisher           | An account that does not necessarily correspond to one person |
| Time             | Date stated in a document    | Server time, ID, interface time                               |
| Scale            | Individual documents         | Hundreds or thousands of interactions                         |

I do not assume that popularity measures truthfulness. Nor do I assume that search results represent a complete list of publications. A missing result may indicate incomplete indexing, restricted access or deleted content.

### Four levels of inference

1. **Observation:** several accounts published the same material.
2. **Coordination:** recurring, independent indicators suggest joint activity.
3. **Automation:** behavioural patterns may indicate the use of software or scheduling tools.
4. **Attribution:** evidence allows the operation to be attributed to a specific entity.

I do not jump from the first level to the fourth. Coordination may be authentic, such as a social campaign, an institutional announcement or a scheduled newsroom publication. Automation is not necessarily malicious either.

### Case study: the fake Pentagon explosion

On 22 May 2023, an image depicting an alleged explosion near the Pentagon appeared on social media. News accounts amplified the claim, including accounts impersonating recognisable brands. Authorities denied the reports. A brief fluctuation in the S&P 500 index was observed while the false story circulated.

The mechanism matters: links preserved in articles can reveal the identifiers of deleted posts and allow their creation times to be reconstructed. However, the earliest discovered post does not prove that the image originated there. Analysis reported by ABC and attributed to Cyabra did not establish coordination among the accounts spreading the false story. Competition among news aggregators to publish first offers an alternative explanation.

Another application of SOCMINT is supporting efforts in a missing-person case. Public-source information can supplement a report submitted to the police. It does not replace emergency services; when life is at risk, I do not delay reporting the situation to conduct my own investigation.

## Recon

### Research question and scope

I begin with the decision the analysis is intended to support. For example, did an announcement attributed to a public authority actually appear on its official channel? Has the same video been published before? Is the observed increase in activity organic?

I define the time range, platforms, language, keywords and collection method. I analyse public announcements, institutions and campaign material; I do not need private information about account operators to reconstruct the spread of information.

I distinguish four access layers: indexed public content, public content available after authentication, authorised research or API access, and private material outside the scope. I do not equate a login wall with an absence of content.

### Searching across platforms

| Platform            | Useful sources                                       | Limitations                                                 |
| ------------------- | ---------------------------------------------------- | ----------------------------------------------------------- |
| X                   | Advanced search, quotes, public posts                | Login requirements, changing operators, incomplete indexing |
| Facebook            | Public pages, Page Transparency, Meta Ad Library     | Filters may be inaccurate; livestreams may disappear        |
| Instagram / Threads | Public content, account information, search engines  | Not all accounts are indexed                                |
| TikTok              | Public videos, descriptions, metadata                | ID creation time may precede publication                    |
| LinkedIn            | Public organisational posts, publication identifiers | Login wall, API restrictions                                |
| Telegram            | Public channels, messages, forwards                  | Edits without complete history, numbering gaps              |
| Discord             | Search within a server I can access                  | Not a global search engine for all servers                  |
| YouTube             | Channels, RSS, Data API, thumbnails                  | The displayed date may not be the UTC date                  |
| Reddit              | Public threads, comments, archives                   | Archival copies may be incomplete                           |
| Bluesky / Mastodon  | Public APIs and search                               | Index coverage, federation, instance differences            |
| WhatsApp            | My own chat export or one shared with consent        | No public index of private conversations                    |

Example search queries for a fictional institutional announcement:

```text
site:x.com "komunikat testowy" "wodociągi"
site:facebook.com "komunikat testowy"
site:instagram.com/p/ "komunikat testowy"
site:t.me "komunikat testowy"
```

On X, useful operators include `from:`, `since:`, `until:`, `lang:`, `filter:media`, `-filter:replies` and `min_faves:`. A popularity filter helps identify amplifiers but excludes low-engagement posts, which may include earlier publications. On Discord, operators such as `in:`, `before:`, `after:` and `has:link` narrow an analysis to material within an accessible channel.

Telegram's public `t.me/s/` preview may expose `<time datetime>` elements containing machine-readable timestamps. Message numbers establish order within one channel, not across different channels.

### I choose tools to match the question, not the other way around

| Tool                                            | Application                                             |
| ----------------------------------------------- | ------------------------------------------------------- |
| WhoPostedWhat, Intelligence X Tools, graph.tips | Query and filter generators                             |
| Instaloader, Osintgram                          | Analysis of accessible Instagram material               |
| Exolyt, Social Blade, HypeAuditor               | Statistics and trends, not evidence of automation       |
| TGStat, Telegram Tracker, Telepathy Community   | Analysis of public channels and their content           |
| YouTube Data Tools, MW Metadata                 | Video and channel metadata, public interactions         |
| Social Searcher, OSINT Combine                  | Cross-platform search                                   |
| Arctic Shift, reveddit                          | Historical Reddit data, subject to coverage limitations |
| WhatsAnalyze                                    | Analysis of a chat export provided for investigation    |
| TweetedAt, Unfurl                               | Interpretation of identifiers and URLs                  |

Tool availability changes rapidly. CrowdTangle, older Facebook query generators and search-engine caches are examples of solutions that should not form the basis of a lasting workflow without checking their current status. Tool version, test date, API availability and data source should be documented.

### Account and publication history

Display names, handles and avatars can change. A stable account identifier helps distinguish a name change from the creation of a new account. For an official institutional profile, I record its URL, name and identifier whenever the platform exposes one.

Account information panels such as Page Transparency and About this account provide additional context: creation dates, name changes and sometimes an approximate country. Location inferred from IP addresses can be misleading. It does not establish an operator's nationality or residence.

A deleted post may leave behind a quotation, reply, URL or archival copy. A gap in message numbering may indicate deletion or inaccessible content, but it does not reconstruct the missing content.

To discover copies of an official announcement, I can use the Wayback Machine and CDX API. Example using a demonstration domain (it will not return real case material):

```bash
curl -sG 'https://web.archive.org/cdx/search/cdx' \
  --data-urlencode 'url=example.org/komunikat' \
  --data-urlencode 'output=json' \
  --data-urlencode 'fl=timestamp,statuscode,digest'
```

A `200` status indicates an HTTP response but does not guarantee that the expected content is present. The capture may contain a login screen. The earliest reliable copy establishes an upper time bound: the material existed no later than the moment it was captured.

## Exploit / Analysis

In this context, exploit means using available information to test a hypothesis, not bypassing platform security controls.

### Snowflake - time encoded in an identifier

Snowflake is an identifier-generation scheme in which some bits represent time relative to a defined epoch. The remaining bits distinguish objects created within the same unit of time. Not every platform uses the same format.

| Platform                  | Numeric ID conversion        | Unit         |
| ------------------------- | ---------------------------- | ------------ |
| X                         | `(id >> 22) + 1288834974657` | Unix ms      |
| Discord                   | `(id >> 22) + 1420070400000` | Unix ms      |
| TikTok                    | `id >> 32`                   | Unix seconds |
| Instagram                 | `(id >> 23) + 1314220021721` | Unix ms      |
| LinkedIn (publication ID) | `id >> 22`                   | Unix ms      |

These formulas apply to the relevant identifier types, not arbitrary numbers found in URLs. Instagram also uses shortcodes that are not directly decimal IDs. Legacy identifiers and format changes require separate verification. On TikTok, ID creation time may differ from the time a video became publicly available.

A local Python example using synthetic identifiers:

```python
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo

EPOCH = datetime(1970, 1, 1, tzinfo=timezone.utc)

def decode_id(platform, value):
    n = int(value)
    if n < 0:
        raise ValueError('ID must be non-negative')
    formulas = {
        'x': lambda n: (n >> 22) + 1288834974657,
        'discord': lambda n: (n >> 22) + 1420070400000,
        'tiktok': lambda n: (n >> 32) * 1000,
        'instagram': lambda n: (n >> 23) + 1314220021721,
        'linkedin': lambda n: n >> 22,
    }
    return EPOCH + timedelta(milliseconds=formulas[platform](n))

reference = datetime(2026, 12, 12, 18, 30, tzinfo=timezone.utc)
ms = int(reference.timestamp() * 1000)
synthetic_id = str((ms - 1288834974657) << 22)
result = decode_id('x', synthetic_id)
assert result == reference
print(result.isoformat())
print(result.astimezone(ZoneInfo('Europe/Warsaw')).isoformat())
```

Expected output: `18:30 UTC` and `19:30 CET`. This tests the calculation, not the existence of a post. In a real analysis, I compare the result with `created_at`, metadata or a reliable archival copy.

**Excel pitfall:** I store identifiers as text. Excel retains only 15 significant digits in numeric fields, whereas Snowflake IDs often contain 19 digits. Losing the final digits can change the identity of the object. In pandas, I explicitly use `dtype={'post_id': 'string'}`.

### Timelines and time zones

I distinguish at least four timestamps:

- the time of the event depicted in the material,
- the time the post was created or published,
- the time of editing or resharing,
- the time the evidence was acquired.

A timestamp in a screenshot may be displayed in the viewer's time zone. In November, 19:38 in London corresponds to 20:38 in Warsaw. If I compare that directly with a post displayed in Warsaw at 20:31, I reverse the sequence of events.

```python
from datetime import datetime
from zoneinfo import ZoneInfo

london = datetime(2026, 11, 18, 19, 38,
                  tzinfo=ZoneInfo('Europe/London'))
print(london.astimezone(ZoneInfo('UTC')).isoformat())
print(london.astimezone(ZoneInfo('Europe/Warsaw')).isoformat())
```

In my table, I retain the original value, the source of the time-zone information and the UTC value. I do not guess an unknown time zone. During daylight-saving transitions, a local time may occur twice or not occur at all; additional context is then necessary.

A repost, quote, forward and screenshot represent different relationship types. A quote's ID describes its own creation time, not the original post's. On X, edits may generate separate identifiers for successive versions; Telegram may indicate an edit without showing the original text. Facebook may allow certain page posts to be backdated. A timeline should therefore account for revision history.

### Coordination, CIB and FIMI

CIB (Coordinated Inauthentic Behavior) concerns coordinated inauthentic behaviour in which the network's conduct matters, rather than merely the opinions expressed. FIMI (Foreign Information Manipulation and Interference) describes information manipulation and interference of a foreign nature. Detecting a cluster alone does not establish foreign involvement.

| Signal                               | Interpretation                       | Alternative explanation            |
| ------------------------------------ | ------------------------------------ | ---------------------------------- |
| Shared popular link                  | Weak                                 | Organic circulation of news        |
| Publications within a short window   | Requires comparison with a baseline  | Breaking news or urgent alert      |
| Repeated text and a distinctive link | Stronger, especially when repeated   | Prewritten campaign template       |
| Similar account creation dates       | Supporting indicator                 | Registration by event participants |
| Recurring campaign parameters        | Possible common distribution process | Legitimate marketing analytics     |
| Shared infrastructure                | Requires additional evidence         | CDN, shared hosting                |
| Regular publication intervals        | Possible scheduling or automation    | Editorial schedule                 |

I analyse pairs of accounts sharing the same object within a short time window, such as 60 seconds. The window is not a universal threshold. I compare 10, 30, 60 and 120 seconds, alongside organic traffic from a comparable period. Recurring relationships across multiple waves are more informative than a single pair.

CooRTweet and the QUT Coordination Network Toolkit support coordination-network research. Gephi helps visualise graphs, but node placement in a visualisation is not evidence. Every edge must have a defined type and weight.

### Normalisation and content similarity

SHA-256 identifies byte-identical files, not all visually equivalent copies. pHash and PDQ help compare image similarity, while TMK and vPDQ support video analysis. Text can be compared using n-grams, Jaccard similarity or MinHash. Thresholds depend on the dataset; short, common phrases produce many false matches.

I do not indiscriminately remove every URL parameter. `src`, `utm_source` and other markers may reveal distribution patterns, whereas some parameters identify entirely different resources. I preserve the complete URL as evidence and create a separate comparison key.

```python
import re
import unicodedata
from urllib.parse import urlsplit, parse_qsl, urlencode, urlunsplit

def tokens(text):
    text = unicodedata.normalize('NFKC', text).casefold()
    return set(re.findall(r'\w+', text))

def jaccard(a, b):
    x, y = tokens(a), tokens(b)
    return len(x & y) / len(x | y) if x | y else 0.0

def comparison_url(url):
    p = urlsplit(url)
    known_tracking = {'src', 'utm_source', 'utm_medium', 'utm_campaign'}
    kept = [(k, v) for k, v in parse_qsl(p.query, keep_blank_values=True)
            if k not in known_tracking]
    return urlunsplit((p.scheme, p.netloc, p.path, urlencode(kept), p.fragment))

print(jaccard('Komunikat TESTOWY!', 'komunikat testowy'))
print(comparison_url('https://example.org/news?id=5&src=k01'))
```

This is simplified normalisation for a controlled dataset, not a universal URL canonicaliser. The similarity score does not measure whether information is true.

### Local analysis of link sharing

The following example works exclusively with fictional records. It does not collect platform data or profile individuals. It compares events by time, groups them by normalised URL and counts pairs of distinct accounts.

```python
from collections import defaultdict, Counter
from itertools import combinations
from datetime import datetime

rows = [
    ('test-a', '2026-12-12T18:00:00+00:00', 'https://example.org/alert?src=a'),
    ('test-b', '2026-12-12T18:00:20+00:00', 'https://example.org/alert?src=b'),
    ('test-c', '2026-12-12T18:00:45+00:00', 'https://example.org/alert?src=c'),
    ('test-d', '2026-12-12T18:08:00+00:00', 'https://example.org/alert?src=d'),
]

groups = defaultdict(list)
for account, timestamp, url in rows:
    groups[comparison_url(url)].append((account, datetime.fromisoformat(timestamp)))

for window in (10, 30, 60, 120):
    edges = Counter()
    for events in groups.values():
        for (a, t1), (b, t2) in combinations(events, 2):
            if a != b and abs((t1 - t2).total_seconds()) <= window:
                edges[tuple(sorted((a, b)))] += 1
    print(window, dict(edges))
```

The code uses the `comparison_url` function from the preceding block. With a 60-second window, I obtain three edges between A, B and C. D does not belong to this cluster, even though it shared the same link. This matters: the time threshold changes the network we observe. For larger datasets, I would use sorting and a sliding window instead of all possible combinations.

### Why bot detectors are not oracles

A classifier's output may depend on language, account type and training data. Botometer and other tools may have limited or historical access to data. Bot-detection research documents substantial errors in both directions: false alarms and missed detections.

An account active around the clock may belong to a newsroom operating in shifts. An account with a default avatar may simply belong to a new user. Identical text may originate from a share button. I therefore describe measurable behaviour instead of labelling an account based on a single characteristic.

Examples discussed in industry research include Doppelganger (cloned media websites), Pravda/Portal Kombat (shared publishing infrastructure), Storm-1516 (recurring content patterns and previously known source accounts), and Overload/Matryoshka (groups of similarly behaving accounts). Every case requires its own evidence; resemblance to a known campaign is not attribution.

## Validation

### Evidence preservation

My minimum evidence package contains the URL, a copy of the page and a full screenshot with temporal context. Where appropriate, I preserve multimedia, machine-readable data, acquisition details and checksums. This approach follows the general principles of the Berkeley Protocol on Digital Open Source Investigations.

SingleFile saves a page as a single HTML file; ArchiveBox supports maintaining a local archive, and Bellingcat's auto-archiver automates preservation of queued material. yt-dlp and gallery-dl can preserve accessible media and metadata. A public archive is a supplementary copy, not a replacement for my own capture.

```bash
# In the evidence directory containing previously captured files
# macOS: shasum; on Linux, use sha256sum

date -u +%Y-%m-%dT%H:%M:%SZ > acquired_utc.txt
shasum -a 256 wpis.html zrzut.png acquired_utc.txt > SHA256SUMS
shasum -a 256 -c SHA256SUMS
```

A hash allows me to detect changes to a file after the hash was calculated. It does not prove that the content was true when captured or that a screenshot had not already been manipulated. I keep originals separate from working copies. I do not submit confidential URLs or material to public archives.

### Analytical spreadsheet

| Field                         | Meaning                                         |
| ----------------------------- | ----------------------------------------------- |
| platform, post_id, account_id | Object identification (IDs stored as text)      |
| original_url, comparison_url  | Original URL and grouping key                   |
| published_utc, displayed_time | Machine-readable time and interface display     |
| event_time, edited_utc        | Event and edit times, if known                  |
| acquired_utc                  | Acquisition time                                |
| relation_type, parent_id      | Relationship type and parent object             |
| source, evidence_file, sha256 | Provenance and preserved evidence               |
| role, confidence, notes       | Role in propagation, confidence and limitations |

I separate facts from interpretation. An example YAML entry for a fictional alert:

```yaml
finding_id: F-001
observation: "Three accounts published the same link within 45 seconds"
source: synthetic_dataset.csv
window_seconds: 60
confidence: high
interpretation: "Candidate link-sharing cluster"
limitations:
  - "No control sample"
  - "No evidence of a common operator"
  - "No evidence of automation"
```

### Monitoring and access limitations

changedetection.io, RSS-Bridge, Visualping and Distill can support monitoring of public websites and institutional announcements. RSS is a useful source when the platform provides it directly. I record content changes and their detection time, remembering that detection time is not publication time.

APIs have limits, different indexing delays and access rules. X API, Meta Content Library and TikTok Research API represent different access models; the DSA also provides routes for researcher access. I do not assume that institutional privileges are available to everyone. I check the provider's documentation for current conditions before beginning collection.

The public nature of information does not remove data-protection obligations. I adapt the scope, retention and access controls of collected material to the purpose of the analysis. I do not use closed conversations or leaked data as substitutes for public sources.

## Mini-lab - one story across two platforms

The following case is fictional. A warning about contaminated water and a video depicting a crowded hospital are circulating in the city of Odrzanów. A newsroom wants to establish the publication sequence and determine whether the material really concerns the city.

| UTC time          | Observation                                                        |
| ----------------- | ------------------------------------------------------------------ |
| 19:31:07          | Earliest discovered microblog post, link with `src=a0`             |
| 19:38             | Video published on a public messaging channel                      |
| 19:39:31          | Channel publishes a link with `src=tg`                             |
| 19:40:03–19:40:35 | Series of 12 posts with similar text and distinct `src` parameters |
| 19:44:12          | Archival copy of the earliest discovered post                      |
| 19:47             | Reply preserving a reference to that post                          |

All times refer to 18 November 2026. In Warsaw, one hour must be added. A screenshot from London showing 19:38 does not establish that the channel published before the post displayed at 20:31 Polish time.

In this scenario, reverse image searching a video frame leads to an article about influenza season dated 14 March 2019, published by a fictional news website from another city. This means the footage does not document the claimed current event. It does not automatically mean that the water-contamination claim itself is false: I verify that independently with the water utility and relevant institutions.

The dataset also contains accounts created on the same day, publishing similar text and links within a short interval, followed by another wave of activity. Shared distribution parameters, text similarity and recurrence provide indicators of coordination. They do not establish whether the accounts are operated by software, one person or several people.

```mermaid
graph LR
 A[Earliest discovered post] --- L[Shared link]
 B[Public channel] --- L
 C[Account cluster] --- L
 D[Older video material] --- A
 E[Institutional announcement] --> F[Claim verification]
```

The graph represents shared objects and analytical relationships, not evidence that accounts are directly controlled by one another. The roles of source, amplifier and verifier should be described independently of popularity.

**Task:** reconstruct the timeline, compare coordination windows, identify at least two alternative hypotheses and prepare a short report. Separate the video verification result, the warning verification result and the coordination assessment. Do not assign an identity or motive to an unknown operator.

## Fix / Defensive perspective

SOCMINT is also useful in SOC operations and crisis communication. An organisation can monitor public mentions of its own brand, false announcements and impersonation of official channels. The greatest value lies in rapid verification and delivering evidence to the appropriate people.

When investigating a suspicious campaign, I first preserve evidence, then contact the owner of the alleged announcement through an independent channel, and finally report violations to the platform or relevant team. I do not repeat unverified claims as facts. If I publish a correction, I identify the source and scope of the verified finding.

An institution's own profiles should have access controls, MFA, documented administrators and official communication channels listed on the organisation's website. During an incident, change history and access to administrative logs are also important. This is a defensive extension of the SOCMINT methodology, not evidence derived from public observation alone.

## Lessons learned

- I preserve material before analysing it.
- IDs and machine-readable timestamps provide a stronger basis for timelines than screenshots alone.
- The earliest discovered post is not necessarily the first post that ever existed.
- Coordination is not automation, and automation is not attribution.
- A shared link may indicate a campaign or organic information circulation.
- Archival material can establish that a video existed earlier, but not every claim about a current event.
- Every access limitation affects the representativeness of the findings.

## Mini-checklist

- [ ] I defined the research question and the decision supported by the analysis.
- [ ] I established the platform scope and time range.
- [ ] I documented search queries.
- [ ] I recorded access methods and limitations.
- [ ] I preserved original URLs.
- [ ] I store identifiers as text.
- [ ] I preserved copies of relevant publications.
- [ ] I recorded acquisition time in UTC.
- [ ] I calculated SHA-256 checksums for evidence files.
- [ ] I separated event time from publication time.
- [ ] I verified time zones.
- [ ] I compared ID-derived timestamps with another source.
- [ ] I accounted for edits and reposts.
- [ ] I distinguished the earliest copy from the original publication.
- [ ] I verified multimedia provenance.
- [ ] I retained original URL parameters.
- [ ] Deduplication did not discard propagation information.
- [ ] I explicitly defined the coordination window.
- [ ] I compared several time thresholds.
- [ ] I considered organic information circulation as a hypothesis.
- [ ] I do not equate coordination with bots.
- [ ] I do not attribute campaigns without additional evidence.
- [ ] Every significant finding has a source and confidence level.
- [ ] I limited collection and retention to the purpose of the analysis.
- [ ] My report includes gaps, alternatives and next steps.

## Tools and documentation

- [TweetedAt](https://oduwsdl.github.io/tweetedat/) and [Unfurl](https://github.com/RyanDFIR/unfurl) - timestamp and URL interpretation.
- [WhoPostedWhat](https://www.whopostedwhat.com/) and [Intelligence X Tools](https://intelx.io/tools) - search.
- [Meta Ad Library](https://www.facebook.com/ads/library/) - public advertisements.
- [YouTube Data Tools](https://ytdt.digitalmethods.net/) and [MW Metadata](https://mattw.io/youtube-metadata/) - video analysis.
- [Wayback Machine](https://web.archive.org/) - historical captures.
- [SingleFile](https://github.com/gildas-lormeau/SingleFile), [ArchiveBox](https://github.com/ArchiveBox/ArchiveBox) and [auto-archiver](https://github.com/bellingcat/auto-archiver) - evidence preservation.
- [CooRTweet](https://github.com/nicolarighetti/CooRTweet) - coordination research.
- [Gephi](https://gephi.org/) - relationship graphs.
- [changedetection.io](https://github.com/dgtlmoon/changedetection.io) - change monitoring.
- Berkeley Protocol on Digital Open Source Investigations (UN, HR/PUB/20/2) - evidence methodology.

Service availability, versions and current usage conditions must be checked before use. The code examples illustrate the methodology using demonstration data.

---

**A good SOCMINT analyst does not mistake the speed at which information spreads for proof that it is true, or behavioural similarity for proof of a common perpetrator.**

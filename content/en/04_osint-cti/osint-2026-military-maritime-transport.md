---
id: osint-2026-military-maritime-transport
title: "Military, maritime and transport OSINT - from observation to verified evidence"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "military-osint",
    "maritime-osint",
    "transport-osint",
    "geoint",
    "imagery-intelligence",
    "ais",
    "imo",
    "mmsi",
    "mid",
    "nmea",
    "sog",
    "cog",
    "ads-b",
    "mode-s",
    "icao",
    "mlat",
    "squawk",
    "gnss",
    "gps-spoofing",
    "jamming",
    "uic",
    "luhn",
    "satellite-imagery",
    "sentinel-1",
    "sentinel-2",
    "sar",
    "copernicus",
    "stac",
    "geojson",
    "gis",
    "qgis",
    "openstreetmap",
    "google-earth",
    "remote-sensing",
    "resolution",
    "metadata",
    "exiftool",
    "c2pa",
    "virin",
    "invid",
    "reverse-image-search",
    "chronolocation",
    "digital-evidence",
    "sha256",
    "chain-of-custody",
    "utc",
    "ach",
    "verification",
    "source-validation",
    "data-quality",
    "correlation",
    "attribution",
    "disinformation",
    "confirmation-bias",
    "opsec",
    "cti",
    "python",
    "csv",
    "json",
    "timeline",
    "risk-analysis",
    "sanctions-compliance",
    "equasis",
    "gisis",
    "fact-checking",
  ]
difficulty: intermediate
shortDescription: "Analysis of historical transport data and satellite imagery, AIS and ADS-B identifiers, metadata validation, correlation of independent sources, and reporting uncertainty."
updatedAt: "2026-12-21"
---

# Military, maritime and transport OSINT - from observation to verified evidence

## Why I write this note

A map shows a vessel that stops reporting its position for several hours. Someone publishes a video of vehicles on social media, claiming it was recorded today. Satellite imagery reveals a change compared with an earlier scene. Each of these observations may be valuable, but none explains what happened on its own.

I am interested in the analytical process that turns such signals into documented findings. Transport analysis introduces an important complication: objects move, identifiers may be outdated, and sources differ in latency and accuracy. What looks like a complete route on a map is often merely a visualization of an incomplete set of points.

The same skills are useful in supply chain risk analysis, infrastructure incident investigations, verification of media reports and documentation of historical events. The exercises in this note use synthetic data and historical civilian observations. I do not reconstruct current military movements or predict the locations of military units.

## Mindset

### Four levels of findings

| Level        | Example                                                                                                 |
| ------------ | ------------------------------------------------------------------------------------------------------- |
| Observation  | An archive contains a record with a particular timestamp and identifier                                 |
| Claim        | A transmitter reports a particular name and destination port                                            |
| Hypothesis   | The data may concern the same vessel as an earlier publication                                          |
| Confirmation | Independent documents and registry records establish the identity during the period under investigation |

I do not conflate these four levels. If a service displays a destination field, I establish that a destination was declared, not that the vessel actually arrived there. If a statement describes an event, I establish who issued it and what evidence supports it.

### Military analysis versus business analysis

In conventional counterparty analysis, much of the information changes relatively slowly. Conflict analysis introduces deliberate deception, rapid loss of relevance, selective publication and a significantly higher cost of misinterpretation. Even an authentic photograph can be used in a false context.

I therefore treat historical military material as an object of information verification, rather than a source of current operational intelligence. I distinguish between category, type, variant and individual asset. Recognizing the general class of an object does not establish its ownership, function or involvement in an event.

### Source independence

Five articles reproducing one press release do not provide five independent confirmations. Two AIS maps may rely on the same receivers. Two algorithms analyzing the same photograph share the limitations of that material.

For each source, I record its provenance, collection time, stated accuracy and dependencies on other sources. Independence concerns how the data was produced, not how many different websites publish it.

```mermaid
flowchart TD
    A[Analytical question] --> B[Historical sources]
    B --> C[Preserve originals]
    C --> D[Normalize timestamps and identifiers]
    D --> E[Assess data quality]
    E --> F[Competing hypotheses]
    F --> G[Report: findings and gaps]
```

## Recon - sources and visual material

### Families of sources

| Source                            | Value                                  | Limitation                                           |
| --------------------------------- | -------------------------------------- | ---------------------------------------------------- |
| Institutional statements          | Official account of an event           | May not contain everything known to the institution  |
| Historical photographs and videos | Evidence of a scene's appearance       | Selective framing, incorrect dates                   |
| Civilian transport registries     | History of identifiers and entities    | Delayed updates                                      |
| AIS and ADS-B                     | Recorded telemetry                     | Incomplete coverage and no guarantee of authenticity |
| Satellites                        | Independent observation of the surface | Resolution, clouds and temporal gaps                 |
| Maps and cartographic archives    | Spatial context                        | Uneven currency                                      |

Catalogues documenting historical equipment losses, such as Oryx, illustrate the difference between the number of documented cases and the actual scale of a phenomenon. Requiring visual evidence limits the dataset to what has been published and recognized; it does not eliminate classification errors or duplicates.

### Old material in a new context

The authenticity of a video and the truthfulness of its caption are separate issues. Footage from a parade, simulator or earlier event may be assigned a new date and an entirely different narrative. When fact-checking, I look for the earliest copy I can find, without assuming that it was the first publication ever made.

Verification involves comparing frames with historical publications, captions, watermarks and the context of the event. InVID-WeVerify helps extract frames for analysis, while reverse image search engines may reveal earlier versions. A search that returns no matches does not prove that the material is new.

I can extract frames locally from my own non-sensitive footage:

```bash
mkdir -p frames
ffmpeg -i demo.mp4 -vf fps=1/10 frames/frame-%04d.png
```

The command saves approximately one frame every ten seconds. For a brief event, this interval may miss a significant scene. I keep working copies separate from the original.

### Metadata, VIRIN and C2PA

EXIF may contain the capture time, camera model and exposure parameters. XMP and IPTC may describe authorship, rights and publication history. All this information requires an assessment of provenance. Exporting an image from a service may remove its metadata.

VIRIN (Visual Information Record Identification Number) is an identifier used in the US visual documentation system. It may contain a declared date, service code, author identifier and image number. The date in the identifier, the capture date and the publication date need not be identical.

C2PA describes the provenance and declared modification history of a file using a signed manifest. I verify the signature, integrity of its binding to the file and trust in the issuer. A valid signature does not establish the truth of an event description, and a missing manifest does not imply forgery.

```bash
exiftool -G1 -a -s demo.jpg
shasum -a 256 demo.jpg
```

On Linux, `sha256sum demo.jpg` is an alternative to the second command. A hash documents the integrity of a particular copy, not its authenticity before collection.

## Analysis - maritime OSINT

### How AIS works

The Automatic Identification System enables information exchange between vessels and shore stations. It uses VHF radio. Information originates from onboard equipment, navigation systems and manually entered fields. Terrestrial and satellite receivers forward some of these messages to aggregators.

```mermaid
flowchart LR
    A[Transponder and sensors] --> B[AIS message]
    B --> C[Receivers]
    C --> D[Aggregator]
    D --> E[Archive]
    E --> F[Quality assessment]
```

There are limitations at every stage. Range depends on propagation conditions and antennas, transmission frequency depends on equipment class and vessel status, satellites do not receive every message, and providers may filter or delay data. Class A AIS position reports from moving vessels often occur at intervals of a few seconds, but this should not be treated as a universal guarantee of archive completeness.

### Dynamic and declared fields

| Field               | Meaning                               | Pitfall                                     |
| ------------------- | ------------------------------------- | ------------------------------------------- |
| Latitude, longitude | Reported position                     | GNSS or data errors                         |
| SOG                 | Speed over ground, in knots           | Not speed through water                     |
| COG                 | Course over ground                    | May differ from the orientation of the hull |
| Heading             | Direction of the bow                  | May be unavailable                          |
| Navigational status | Navigation status                     | May be outdated                             |
| Draught             | Vessel draught                        | Declared field, not a cargo measurement     |
| Destination and ETA | Declared destination and arrival time | May refer to a previous voyage              |

One knot equals one nautical mile per hour, or 1.852 km/h. I do not mix units in reports. An "under way" status combined with low SOG may have several explanations and is not evidence of wrongdoing on its own.

### IMO, MMSI, name and flag

An IMO number is a persistent identifier for a vessel covered by the IMO numbering scheme. In its conventional format, it contains seven digits, the last of which is a check digit. A change of name, owner or flag does not in itself change the IMO number.

MMSI is a nine-digit maritime station identifier. In a typical ship MMSI, the first three digits constitute the MID, associated with the administration assigning the identifier. Other classes of stations use different formats. An MMSI may change following a change of registration, and valid syntax does not establish ownership or identity.

| Identifier | Characteristics                                               |
| ---------- | ------------------------------------------------------------- |
| IMO        | Generally permanent for a vessel covered by the scheme        |
| MMSI       | Associated with a radio station and administrative assignment |
| Call sign  | Radio call sign, subject to change                            |
| Name       | Declared name, which may be duplicated or changed             |
| Flag       | Registration, not necessarily the owner's country             |

Equasis and IMO GISIS support verification of registry information. Identifier history should be interpreted as of the date of the event under investigation, rather than solely on the basis of the vessel's current record.

### Validating an IMO number

I multiply the first six digits by 7, 6, 5, 4, 3 and 2, respectively. The last digit of the sum should match the check digit. I use a synthetic example without asserting that the number belongs to a real vessel.

```python
def valid_imo(value: str) -> bool:
    value = value.strip()
    if len(value) != 7 or not value.isascii() or not value.isdigit():
        return False
    total = sum(int(d) * w for d, w in zip(value[:6], range(7, 1, -1)))
    return total % 10 == int(value[-1])

assert valid_imo("1234567")
assert not valid_imo("1234568")
assert not valid_imo("123456")
assert not valid_imo("ABC4567")
```

For the digits 123456, the sum is 77. The check digit is 7. The algorithm detects some transcription errors, but does not check whether the number exists in a registry. A copied valid identifier will still pass the test.

### NMEA and AIS message structure

AIS messages can be carried in NMEA sentences such as AIVDM. These contain an encoded payload and a sentence checksum. Multipart messages must be assembled correctly before interpretation. Class A position reports (types 1–3) differ from static and voyage-related messages (type 5). A missing name in a position record is therefore normal.

A decoder interprets a format; it does not establish the truthfulness of a message. I distinguish syntax errors, unavailable fields and substantive inconsistencies. Missing values should not be converted to zero, because zero may have a valid physical meaning.

### Data gaps and anomalies

A gap in the data may result from receiver coverage, equipment failure, an interruption in export, filtering or a lack of transmissions. Position inconsistencies may result from measurement errors, decoding errors, incorrect identifiers or signal manipulation. None of these explanations is automatically confirmed.

I do not interpolate missing observations as though they were measurements. If I visualize a hypothetical connection between points, I label it as interpolation. In a report, I distinguish the number of records from the number of genuinely independent observations: multiple stations may receive the same message.

### The historical Yi Peng 3 case

In November 2024, two submarine cables in the Baltic Sea were damaged. Reports concerning the incident mentioned the bulk carrier Yi Peng 3. This illustrates the limitations of historical data: the portion of the AIS archive considered in this case began after the reported time of the damage. It contained information about the vessel's subsequent behavior but did not document the moment of the incident itself.

Such a dataset cannot independently establish the cause of the damage, the crew's intent or legal responsibility. Establishing the mechanism of damage requires other evidence, including inspections of the infrastructure and findings by the relevant authorities.

I apply the same reasoning to ICT incidents: temporal correlation between an event and a user's activity is insufficient evidence that the user caused the incident.

## Analysis - aviation and rail transport

### ADS-B and Mode S

Automatic Dependent Surveillance–Broadcast enables aircraft to broadcast identifying information and flight parameters. "Dependent" refers to its reliance on an onboard navigation information source. Mode S is a surveillance system that uses selective transponder addressing; ADS-B can use extended Mode S messages on 1090 MHz.

Civilian archives may contain an ICAO address, callsign, altitude, ground speed and other parameters. Availability depends on the message and data source. A callsign is not the same as an aircraft registration, and a registration does not necessarily identify a specific flight.

An ICAO aircraft address is 24 bits long and is often represented by six hexadecimal characters. Correct formatting is only the first test. An address may be misconfigured or changed in accordance with relevant procedures.

### MLAT and data quality

Multilateration (MLAT) determines position using differences in signal arrival time at synchronized receivers. It is not identical to a position transmitted through ADS-B. Receiver geometry, synchronization and signal quality affect the result.

| Parameter           | Interpretation                                |
| ------------------- | --------------------------------------------- |
| NIC                 | Navigation Integrity Category                 |
| NACp                | Navigation Accuracy Category for Position     |
| Squawk              | Transponder code, not a persistent identifier |
| Barometric altitude | Altitude derived from pressure measurements   |
| Geometric altitude  | Geometrically determined altitude             |

A low quality indicator may have many causes. It is not automatic evidence of jamming. A high quality indicator does not rule out manipulation. Data from different positioning methods should not be treated as equally accurate.

### Land transport and UIC numbering

European rail transport uses twelve-digit European Vehicle Numbers (EVNs), commonly referred to as UIC numbers. The code contains classification information and a check digit. The exact meaning of individual segments depends on vehicle type and the applicable numbering scheme.

The check digit is calculated using a method similar to the Luhn algorithm: the eleven digits of the prefix are multiplied alternately by 2 and 1, the digits of the products are summed, and the check digit is chosen to reach the next multiple of ten (or zero if the sum is already divisible by ten).

```python
def valid_evn(value: str) -> bool:
    digits = value.replace(" ", "").replace("-", "")
    if len(digits) != 12 or not digits.isascii() or not digits.isdigit():
        return False
    total = 0
    for i, char in enumerate(digits[:11]):
        product = int(char) * (2 if i % 2 == 0 else 1)
        total += product // 10 + product % 10
    return (-total) % 10 == int(digits[-1])

assert valid_evn("21 81 2471 217 3")
assert not valid_evn("21 81 2471 217 4")
```

A railway vehicle number is not a shipment number. It does not establish the contents of a wagon or its future destination. Similarly, general infrastructure maps describe existing network elements, not their actual use by a particular shipment.

## Analysis - GEOINT, maps and satellites

### Optical versus radar imagery

Sentinel-2 uses multispectral imaging of reflected light. Selected bands have a pixel size of 10 m, while others have a pixel size of 20 or 60 m. Sentinel-1 uses synthetic aperture radar (SAR), which does not depend on sunlight and can observe the surface through most cloud cover.

| Property         | Optical imagery                         | SAR                                |
| ---------------- | --------------------------------------- | ---------------------------------- |
| Signal source    | Reflected radiation                     | Its own radar signal               |
| Night            | Usually no useful visible-light imagery | Observation is possible            |
| Clouds           | May obscure the surface                 | Usually do not prevent observation |
| Interpretation   | Color and texture                       | Scattering, geometry, polarization |
| Typical problems | Shadows, clouds, fog                    | Speckle, layover, radar shadow     |

Pixel size is not necessarily equal to the sensor's actual spatial resolving power. A 10 m pixel represents approximately 100 m² on flat terrain. This does not mean that every object of that size can be identified. A bright radar return may indicate strong reflection, but it does not necessarily establish a particular type of object.

### Time, clouds and missing observations

A satellite scene is a sample in time. If an image from Monday shows state A and an image from Friday shows state B, the change occurred between the observations, provided that the scenes are comparable. I do not know the exact hour simply because both files have precise timestamps.

Cloud cover across an entire scene does not necessarily correspond to cloud cover over the area of interest. A scene with low overall cloud cover may be locally unusable. The absence of optical imagery is not evidence that an event did not occur. In historical analysis, I also document unsuccessful observations and the reasons for rejecting them.

### STAC and imagery cataloguing

SpatioTemporal Asset Catalog is a standard for describing geospatial assets. An Item describes an individual resource, a Collection groups resources, and an Asset points to a file or service. The `datetime`, `geometry` and `bbox` fields, together with sensor metadata, help establish whether a scene addresses the research question.

An example of reading metadata locally from a previously saved civilian scene:

```bash
jq '{id, datetime: .properties.datetime, cloud_cover: .properties["eo:cloud_cover"], assets: (.assets | keys)}' scene.json
```

Copernicus Browser, STAC catalogues, Google Earth Pro and Esri Wayback offer different ways to browse historical material. QGIS allows saved layers to be analyzed offline. When working with mosaics, I distinguish the layer release date from the acquisition date of an individual tile. A mosaic may combine imagery from different days.

### Timestamp metadata and chronology

A timestamp without a time zone is incomplete. EXIF may indicate the camera's local time, a service may record the publication time, and an archive may record the reception time. I normalize timestamps to UTC while retaining their original values and noting whether the time zone was explicitly supplied or assumed. I do not arbitrarily assign a time zone to an ambiguous timestamp.

For example, `2025-01-18T14:30:00+01:00` means `2025-01-18T13:30:00Z`, whereas the same clock time with an offset of `-05:00` means `19:30Z`. The difference is six hours. When examining a historical civilian photograph, a discrepancy between the lighting and the declared time is a lead to investigate, not independent proof that the timestamp was falsified.

### GNSS: jamming and spoofing

Jamming interferes with reception of navigation signals. Spoofing introduces false navigation information in a way that may cause a receiver to calculate an incorrect position or time. These are different mechanisms, although both may produce unreliable telemetry.

External GNSS quality maps and institutional reports are useful for retrospective assessment of the phenomenon at a regional scale. However, they usually present indirect indicators and cannot independently establish who is responsible for interference. I do not attribute every GPS anomaly to deliberate activity.

## Validation - evidence and hypotheses

### Analysis of Competing Hypotheses (ACH)

In Analysis of Competing Hypotheses, I examine which observations contradict each possible explanation. I do not limit myself to collecting evidence that supports my initial intuition. The following example concerns a fictional civilian transport archive.

| Evidence                                                               | H1: export error | H2: no transmission                            | H3: identification error |
| ---------------------------------------------------------------------- | ---------------- | ---------------------------------------------- | ------------------------ |
| Archive A contains no records                                          | Consistent       | Consistent                                     | Possible                 |
| Independent archive B contains messages                                | Consistent       | Contradicts a complete absence of transmission | Requires assessment      |
| Registry confirms the identifier during the period under investigation | Neutral          | Neutral                                        | Weakens the hypothesis   |
| No information about receiver A's configuration                        | Unknown          | Unknown                                        | Neutral                  |

I do not mechanically count positive and negative indicators. One strong piece of evidence may carry more weight than several weak ones. Dependent observations should not increase confidence multiple times.

### Evidence record model

Each observation should have its own identifier and provenance trail. It is useful to distinguish the time of the event from the time of collection, and precision from confidence in the interpretation.

```yaml
observation_id: OBS-001
source_id: ARCHIVE-A
source_type: historical-civil-transport-record
observed_at: "2025-01-10T12:00:00Z"
collected_at: "2026-12-21T09:00:00Z"
time_precision: minute
claim: "The archive contains a record for identifier DEMO-01"
confidence: high
limitations:
  - "The transmitter's identity has not been confirmed outside the demonstration dataset"
  - "No information about archive completeness"
```

In a real report, I add the source URI, a hash of the original file and a reference to the preserved copy. I do not include the author's personal data unless it is necessary to establish the finding.

### Confidence levels and inconsistencies

High confidence means strong and relevant evidence, not absolute certainty. Medium confidence means credible indications with significant limitations. Low confidence means a hypothesis that requires further verification. "Undetermined" is a valid result. I do not assign percentages without a justified calibration method.

When sources disagree, I do not choose the version repeated by the greatest number of websites. I distinguish the meanings of the terms used, examine primary sources and document unresolved differences. For example, "arrived" might mean entering a port, beginning a port stay or completing clearance. Two different dates do not necessarily indicate an error if they describe different events.

## Mini-lab - quality control of a civilian archive

### Objective and synthetic data

This exercise requires neither internet access nor external libraries. I analyze fictional records from two archives, normalize timestamps, identify duplicates and establish whether there is a gap in the dataset. I do not calculate the object's position or reconstruct a route. The result helps establish what I do not know about the completeness of the dataset.

```python
from datetime import datetime, timezone

rows = [
    ("A", "DEMO-01", "2025-01-10T10:00:00Z"),
    ("A", "DEMO-01", "2025-01-10T11:00:00+01:00"),
    ("A", "DEMO-01", "2025-01-10T10:10:00Z"),
    ("A", "DEMO-01", "2025-01-10T11:00:00Z"),
    ("B", "DEMO-01", "2025-01-10T10:35:00Z"),
]

def utc(value):
    dt = datetime.fromisoformat(value.replace("Z", "+00:00"))
    if dt.tzinfo is None:
        raise ValueError("Unknown time zone")
    return dt.astimezone(timezone.utc)

def source_times(rows, source, object_id):
    return sorted({utc(t) for s, obj, t in rows
                   if s == source and obj == object_id})

def gaps(times, threshold_minutes=30):
    return [(a, b, (b-a).total_seconds()/60)
            for a, b in zip(times, times[1:])
            if (b-a).total_seconds() > threshold_minutes*60]

a = source_times(rows, "A", "DEMO-01")
b = source_times(rows, "B", "DEMO-01")
assert len(a) == 3
assert len(gaps(a)) == 1
assert gaps(a)[0][2] == 50
assert a[1] < b[0] < a[2]
assert utc("2025-01-10T11:00:00+01:00") == a[0]
try:
    utc("2025-01-10T11:00:00")
except ValueError:
    pass
else:
    raise AssertionError("A timestamp without a time zone should be rejected")
print("A: 3 unique timestamps; 1 gap lasting 50 minutes")
print("B: contains a record within the gap in A")
print("Conclusion: the gap in A does not establish a complete absence of transmission")
```

### Interpreting the results

Archive A contains four rows but only three unique timestamps after normalization. The defined threshold of 30 minutes is an arbitrary parameter of the exercise, not a universal definition of an anomaly. There is a 50-minute gap between 10:10 and 11:00. Archive B contains a record within this interval. If B genuinely originates from an independent measurement, this weakens the hypothesis of a complete absence of transmission. In the synthetic dataset, deduplication by timestamp is a deliberate simplification; in production, I consider the message identifier, message type, source and payload.

## Fix - reporting and applications in CTI

### A report that can be verified

I begin a report with the research question, time frame and principal findings. I then present the sources, normalization method, limitations and rejected hypotheses. Conclusions must not extend beyond the evidence. If the investigation cannot establish the cause of an event, I state this explicitly.

When analyzing risk associated with transport providers, I primarily verify shipping documents, counterparty declarations and registry history. Where potential sanctions-related irregularities arise, OSINT findings provide a basis for further compliance assessment, not an automatic determination that the law has been violated. Current legal findings and sanctions status require verification against official sources as of the decision date.

### 28. OPSEC and data minimization

I work with public historical material and demonstration data. I distinguish the collection of material from its publication. In a military context, it is particularly important to assess whether combining seemingly innocuous data reveals current operational information. I do not publish sensitive locations or current routes of military units. Specific legal rules concerning photography and the dissemination of information require separate verification of applicable legislation.

## Lessons learned

- A map is a visualization of a dataset, not a complete record of reality.
- A valid check digit confirms a format, not an identity.
- An authentic photograph can be presented in a false context.
- Radar and optical imagery have different limitations; they are not unconditionally interchangeable.
- Absence of an observation and observation of an absence are different statements.
- The value of analysis comes from the quality and independence of evidence, not the number of tools used.

## Mini-checklist

- [ ] I have defined the analytical question and historical scope.
- [ ] I have determined the data classification and sensitivity.
- [ ] I have recorded primary sources.
- [ ] I have distinguished event, publication and collection times.
- [ ] I have preserved original timestamps.
- [ ] I have normalized known time zones to UTC.
- [ ] I do not guess an unknown time zone.
- [ ] I have preserved originals and recorded SHA-256 hashes.
- [ ] I have separated declared data from measured data.
- [ ] I have validated identifier formats.
- [ ] I do not equate valid formatting with authenticity.
- [ ] I have accounted for changes in identifiers over time.
- [ ] I have examined dependencies between sources.
- [ ] I have deduplicated records according to justified rules.
- [ ] I have documented gaps in the archive.
- [ ] I do not present interpolation as measurement.
- [ ] I have considered sensor quality and coverage.
- [ ] I have checked image resolution and acquisition dates.
- [ ] I have distinguished mosaic release dates from image acquisition dates.
- [ ] I have examined alternative hypotheses.
- [ ] I have recorded inconsistencies and limitations.
- [ ] Every significant finding has a confidence level.
- [ ] I have minimized personal data and sensitive information.
- [ ] The report distinguishes observations, claims and conclusions.
- [ ] Another analyst can verify my findings using the preserved data.

**A good OSINT analyst is not one who can draw the most convincing map. It is one who can demonstrate which elements of that map are observations, which are interpretations, and which remain unconfirmed.**

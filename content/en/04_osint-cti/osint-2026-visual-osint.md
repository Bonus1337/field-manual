---
id: osint-2026-visual-osint
title: "Visual OSINT - from digital traces to verified findings"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "visual-osint",
    "verification",
    "digital-evidence",
    "false-positives",
    "identity-correlation",
    "username",
    "transliteration",
    "sherlock",
    "maigret",
    "reverse-image-search",
    "google-lens",
    "bing-visual-search",
    "tineye",
    "image-hashing",
    "phash",
    "dhash",
    "sha256",
    "wayback-machine",
    "metadata",
    "exif",
    "iptc",
    "xmp",
    "exiftool",
    "c2pa",
    "synthid",
    "content-credentials",
    "image-forensics",
    "ela",
    "forensically",
    "ffmpeg",
    "ffprobe",
    "invid-weverify",
    "ocr",
    "tesseract",
    "whisper",
    "geoint",
    "geolocation",
    "chronolocation",
    "openstreetmap",
    "geoportal",
    "street-view",
    "mapillary",
    "suncalc",
    "opsec",
    "data-minimization",
    "disinformation",
    "source-validation",
  ]
difficulty: beginner
shortDescription: "Verifying public sources, reverse image search, metadata and video analysis, geolocation of public landmarks, and assessing the strength of evidence without jumping to conclusions."
updatedAt: "2026-12-08"
---

# Visual OSINT - from digital traces to verified findings

## Why I write this note

In OSINT, it is easy to confuse finding information with confirming it. A search engine returns an image similar to my material, a tool shows a dozen accounts with identical names, and metadata points to a specific date. Each result looks convincing. None is necessarily true.

What interests me most is the process of moving from an observation to a finding that another analyst can independently verify. I do not want to build the most extensive possible profile of a person. I want to answer a specific question: whether a photograph offered to a newsroom actually depicts the claimed event, whether it has been published before, or whether an account is impersonating an organisation.

The exercises in this note involve my own accounts, fictional data and public landmarks. I distinguish file authenticity, the accuracy of its description, authorship and personal identity. These are four different problems.

## Mindset - a match is not proof

The historical Silk Road investigation illustrates the distinction between a lead and evidence. Analysis of public posts gave investigators a direction, while material recovered from devices and infrastructure supported much stronger findings. An earlier hypothesis involving another person proved wrong. The lesson is not that one username is sufficient for identification. It is that hypotheses require verification, including through sources beyond OSINT.

| Concept       | Meaning in practice                                           |
| ------------- | ------------------------------------------------------------- |
| Observation   | What is actually present in the material                      |
| Hypothesis    | A possible explanation for an observation                     |
| Link          | Information supporting a connection between sources           |
| Contradiction | Information challenging the proposed connection               |
| Finding       | A conclusion with a defined scope, basis and confidence level |
| Gap           | Information that could not be confirmed                       |

For example, two profiles use the same graphic. The observation is true, but the hypothesis that they share an owner may be false. The graphic could come from a stock image library or have been copied. Even several matching characteristics do not constitute independent evidence if they were all copied from a single source.

### Identifiers and their limitations

A full name is not a unique key. Usernames can be shared, email addresses and telephone numbers can change owners, and avatars can be copied. An internal account identifier may be more stable than a display name, but it identifies an account on a platform, not necessarily the person operating it. Transliteration differences, diacritics and spelling variants can also produce false negatives.

When verifying my own assets or an organisation's official accounts, I record the name, observation date and source confirming the affiliation. An official website linking to an account is more valuable evidence than a matching username alone. I also check whether the link leads to a compromised or outdated profile.

I do not use password recovery procedures as passive sources: they may trigger notifications and interfere with an account. Public availability of information does not imply an unrestricted right to process it further.

## Recon - automated results require manual review

Sherlock and Maigret automate checks for the availability of profile URLs. Their mechanism relies on service-specific rules involving HTTP responses, redirects or page content. These rules can become outdated.

```text
Account name -> URL template -> HTTP response -> rule -> candidate
                                                           |
                                                     manual review
```

HTTP 200 does not mean that a profile exists. A service may return an error page with a success status code (soft 404). CAPTCHA, WAF, geographic restrictions, account suspension or interface changes can produce misleading responses. Some matches are technically correct but substantively wrong: the address exists, but it belongs to a different entity.

In one experiment, four random usernames returned a recurring set of approximately 11-12 matches. For a public organisation's username, manual review revealed both phantom profiles and genuine accounts belonging to other users. This is an observation from a specific measurement, not a universal measure of tool effectiveness.

### Negative control in my own environment

On a local test server, I prepare two URLs: a genuine profile page and a nonexistent profile page that returns HTTP 200. I then compare their content:

```bash
curl -s -i http://localhost:8000/profile/test
curl -s -i http://localhost:8000/profile/nonexistent
```

If both return the same status, I know that checking the HTTP status code alone is insufficient. This simple test explains the origin of false positives without collecting other people's data.

### Verification matrix

| Verdict           | Meaning                                                                   |
| ----------------- | ------------------------------------------------------------------------- |
| Confirmed         | Independent, reliable evidence supports the specific finding              |
| Probable          | Some information is consistent, but a significant gap remains             |
| Excluded          | The material contains a decisive contradiction or the result is a phantom |
| Insufficient data | The source does not resolve the question                                  |

I do not turn similarities into an artificial confidence percentage. I also look for information that could disprove my hypothesis. Different languages or activity hours are not, on their own, proof that accounts are unrelated: people travel, use multiple languages, and accounts may be operated by teams.

## Reverse image search - three different problems

Image search can mean looking for copies of a file, searching for visually similar content, or comparing biometric facial features. I do not treat these categories as interchangeable. Verifying an image does not require identifying the person depicted in it.

| Tool               | Application                         | Limitation                                                                  |
| ------------------ | ----------------------------------- | --------------------------------------------------------------------------- |
| TinEye             | Image copies and transformations    | Incomplete index; indexing date is not capture date                         |
| Google Lens        | Objects, text and visual matches    | A similar result may depict a different object                              |
| Bing Visual Search | Visual search and image regions     | Different index coverage and available features                             |
| Yandex Images      | Alternative image index             | Different source coverage and risks of sending files to an external service |
| Wayback Machine    | Historical versions of public pages | Absence of an archived copy does not mean absence of publication            |

Biometric face search services form a separate category involving risks of misidentification and processing special-category data. A similarity score does not establish identity. My public-material verification workflow does not require these services.

### Cryptographic hash versus perceptual hash

SHA-256 verifies byte-level integrity. Changing a single byte can completely change the result. Perceptual hashing, by contrast, approximately compares visual content, for example after resizing or recompression.

- aHash compares brightness against an average value.
- dHash relies on brightness differences between neighbouring pixels.
- pHash uses frequency-domain characteristics of an image.

Hamming distance measures the number of differing bits. A small distance indicates similarity according to a particular algorithm, not image identity. Cropping, mirroring and substantial compositional changes may alter the perceptual hash.

Local example (my own photograph of a public landmark):

```bash
python -m pip install Pillow ImageHash
```

```python
from PIL import Image, ImageOps
import imagehash

with Image.open('obiekt.jpg') as img:
    original = imagehash.phash(img)
    mirrored = imagehash.phash(ImageOps.mirror(img))
    resized = imagehash.phash(img.resize((640, 480)))
    print('original:', original)
    print('mirror distance:', original - mirrored)
    print('resize distance:', original - resized)
```

This is an experiment to perform independently, not a benchmark result. The dimensions in the example may change the image's aspect ratio, which also affects the comparison.

### Preparing the image region and checking publication history

When analysing public press material showing a building or product, I can prepare working copies with different crops. I separate the relevant object from borders, captions and interface elements that may dominate the search. I compare results from several indexes, including a mirrored version if I suspect the material has been reused. I retain the original file unchanged.

The oldest copy found is not necessarily the first publication. The largest copy is not necessarily the original: it may have been digitally upscaled. I record indexing dates, publication dates and claimed capture dates separately. The earliest reliable publication establishes that the image existed no later than that moment.

A fact-checking example: footage described as flooding in Nysa had previously been published in connection with flooding in Lisbon in 2022. Finding older footage undermines the new description, even if the video itself has not been digitally manipulated.

## Exploit - where trust in images breaks down

### Authentic photograph, false context

A genuine image can be attributed to a different place, date or event. A deepfake detector alone cannot solve this problem. I verify the claim about the image, not just the image itself.

### AI-generated images

The absence of an older copy online does not prove that a photograph is authentic. It may be new, private, modified or generated. Generative models can mix real-world elements such as road signs, architecture and text. Such inconsistencies justify further investigation, but a single artefact is insufficient for a verdict.

C2PA and Content Credentials describe provenance and transformation history through signed assertions. SynthID is an example of watermarking AI-generated content. A valid signature supports a particular provenance assertion and the integrity of the signed data; it does not guarantee that the depicted scene is real. The absence of a signature or watermark is inconclusive: a platform may have stripped metadata or the image may have been saved again.

AI detectors produce results dependent on their test datasets and the type of generator. I do not use their output as an automatic verdict.

## Validation - photo and video metadata

| Family | What it may contain                                   |
| ------ | ----------------------------------------------------- |
| EXIF   | Exposure settings, device model, time, GPS, thumbnail |
| IPTC   | Editorial description, author, rights, keywords       |
| XMP    | Editing data, application and device information      |
| C2PA   | Signed assertions about provenance and changes        |

Metadata is information stored in a file, not independent evidence about the world. It can be modified and copied. Device clocks may be incorrect. Missing fields can result from compression, privacy settings or normal platform behaviour.

### ExifTool - reading a working copy

```bash
exiftool -a -G1 -s obiekt.jpg
exiftool -a -G1 -s -time:all obiekt.jpg
exiftool -a -G1 -s -Make -Model -Software -ImageSize obiekt.jpg
exiftool -b -ThumbnailImage obiekt.jpg > miniatura.jpg
```

`-a` includes duplicate tags, `-G1` displays the group, `-s` returns technical tag names, and `-b` extracts binary data. If a file contains no thumbnail, the output may be empty.

A thumbnail may retain an earlier image region even after the main image has been cropped. This matters both for authenticity analysis and for protecting privacy before publishing my own files.

### Timestamp pitfalls

`DateTimeOriginal` often does not contain a time zone. `OffsetTimeOriginal` may provide an offset if one was recorded. QuickTime dates may be interpreted as UTC or local time depending on the device and tool. `FileModifyDate` relates to the filesystem and does not necessarily indicate when a photograph was taken.

```bash
ffprobe -v error -show_entries format_tags=creation_time,encoder -of json film.mp4
exiftool -G1 -s -CreateDate film.mp4
exiftool -G1 -s -api QuickTimeUTC -CreateDate film.mp4
```

Comparing interpretations does not automatically establish the correct time zone. I record the raw values and my assumptions, then corroborate the time using another source.

### What remains after sending a file

Social networks and messaging applications often reduce resolution and remove metadata when sending photographs. Sending a photograph as a document may preserve the original. Behaviour depends on the application, version and sharing method. A controlled test using my own file is preferable to relying on a fixed table of platform behaviour.

### Compression analysis and image forensics

ELA (Error Level Analysis) highlights differences produced during JPEG recompression. It can help identify regions worth investigating, but a bright area is not automatically evidence of compositing. Text, high-contrast edges, repeated saves and editing software affect the result. Forensically provides tools including noise analysis, clone detection and error level analysis. Failure to detect traces does not prove that no editing occurred.

## Video as a collection of observations

A recording can contain multiple shots, text, audio and metadata. I analyse these layers separately. A codec keyframe is not synonymous with a scene change. The former supports decoding; the latter describes a change in visual content.

```bash
ffprobe -v error -select_streams v:0 -skip_frame nokey \
  -show_entries frame=pts_time -of csv=p=0 film.mp4
mkdir -p klatki
ffmpeg -i film.mp4 -vf "fps=1/3" klatki/frame_%04d.jpg
ffmpeg -i film.mp4 -vf "select='gt(scene,0.3)'" \
  -fps_mode vfr klatki/scene_%04d.jpg
```

The `0.3` threshold is a starting point. Two dark scenes may change without exceeding that threshold. I therefore compare automated selection with periodic sampling and manual review. InVID-WeVerify can help extract frames for fact-checking public videos.

A video's publication time, upload time and recording time do not necessarily coincide. I do not present a date returned by the platform as the date of the event. Subtitles and transcription tools such as Whisper help search the content of a recording, but may misrecognise names and numbers.

### OCR - text is another source of hypotheses

```bash
tesseract publiczny_plakat.jpg stdout -l pol --psm 11
```

The OCR language model must match the text. A Polish model can still misread a diacritic, digit or letter. `--psm 11` is used to detect sparse text. I mark unreadable fragments as uncertain rather than filling them in from imagination. Blurring does not guarantee effective redaction of data in published material.

## GEOINT - verifying public landmarks and events

Visual geolocation involves progressively checking whether an image is consistent with its real-world surroundings. In this note, I apply it to public monuments, publicly accessible infrastructure and press material, not to determining a person's private whereabouts.

When verifying a claimed location, I consider the arrangement of objects, road geometry, architecture, signage and relative positions of features. One similar facade is not enough. Three matching features may be a useful working rule, but they should genuinely be independent. If all arise from the same standard building design, their evidentiary value is limited.

| Source                                 | Role in verification                                 |
| -------------------------------------- | ---------------------------------------------------- |
| OpenStreetMap                          | Geometry and descriptions of public features         |
| Google Street View / Apple Look Around | Comparing the appearance of a public location        |
| Mapillary                              | Additional ground-level photographs, uneven coverage |
| Geoportal                              | Orthophotos, spatial data and historical material    |
| Copernicus Browser                     | Observing spatial changes across different dates     |

Every map has a date and limitations. The absence of a feature in the OSM database does not mean it is absent on the ground. A panorama from several years ago may not show a new sign or renovation. For an AI-generated image, the appearance of one matching element does not establish that the entire scene even exists.

### Chronolocation - a range rather than false precision

A reliable publication date provides an upper bound for the capture time of an image. A visible feature with a documented construction date may provide a lower bound. For example, a photograph of a public monument unveiled in May and shared in July most likely depicts its state within that interval, provided it is not a rendering or composite.

Shadows, weather and vegetation can support interpretation, but their usefulness depends on scene geometry, date and material quality. SunCalc allows me to check the Sun's position for a known location and time. I do not derive an exact hour from one uncertain shadow measurement.

AI may propose a location hypothesis, but a confidently stated city name is not confirmation. A model may also invent missing parts of an image. Reconstructing an obscured face does not reliably recover a person's actual appearance.

## Mini-lab - is the photograph suitable for publication?

I adopt a fictional newsroom scenario. I receive a photograph of a public landmark described as current, and my task is to assess its provenance and context. I do not investigate the author's private life.

I prepare my own photograph and a resized copy. I retain the original, calculate SHA-256, compare metadata and perceptual hashes, and then analyse the difference between the claim and what I can actually demonstrate.

```bash
mkdir -p evidence working
cp obiekt.jpg evidence/original.jpg
shasum -a 256 evidence/original.jpg > evidence/sha256.txt
exiftool -a -G1 -s evidence/original.jpg > working/metadata.txt
```

On Linux, `sha256sum` is an alternative. The hash confirms consistency with the recorded state of the file, not its authenticity or authorship.

A fictional example involving a photograph of an industrial hall: a full-size copy from an earlier publication provides strong evidence about provenance. Five matching features of public infrastructure support the description of the scene. The device clock indicates 14:31, but without time-zone information it does not justify reporting an exact hour. A stock avatar on the account does not prove who took the photograph. Rights to the image remain a separate question requiring licensing documentation or additional material from the supplier.

| Question                             | Example result           | Limitation                            |
| ------------------------------------ | ------------------------ | ------------------------------------- |
| Do the files depict the same scene?  | Matching visual features | The copy may have been transformed    |
| Is the claimed time credible?        | Partial consistency      | Device clock time zone unknown        |
| Has the image been published before? | Earlier copy found       | Not necessarily the first publication |
| Does the supplier hold the rights?   | Insufficient data        | Licensing confirmation required       |

Decision: I do not treat technical similarity or early publication as automatic proof of authorship. I ask the supplier for confirmation of rights and original material if necessary for the decision.

## Fix - how I document findings

Instead of a list of links, I create an evidence table. Each observation has a source, acquisition date and description of limitations. I store originals separately from working copies. I do not remove metadata from the original, but I inspect it in the copy intended for sharing.

```yaml
case_id: FM-VISUAL-001
question: "Does the public photograph correspond to the claimed event?"
artifact: evidence/original.jpg
sha256: "<insert actual hash>"
acquired_at_utc: "<insert acquisition time>"
observations:
  - claim: "Appearance of the public landmark is consistent"
    source: "public documentation of the landmark"
    confidence: medium
limitations:
  - "Unconfirmed capture date"
  - "No licensing document"
conclusion: "Further verification required"
```

When publishing material, I also inspect backgrounds, reflections, visible documents, device screens, thumbnails and metadata. In the public version of a report, I retain only information needed to explain the finding. I omit personal details irrelevant to the objective. Collecting information about people and biometric recognition require a separate legal assessment; I do not equate public availability with permission for arbitrary processing.

For material concerning child exploitation, the appropriate route is an official report, for example through Europol's Trace an Object programme, without publishing speculation or victims' details on social media.

## Lessons learned

- A search result is a candidate, not a finding.
- An account identifier is not automatically a personal identifier.
- Image similarity does not prove authorship or identity.
- The oldest publication found is not necessarily the first.
- Metadata may be accurate, modified, removed or misinterpreted.
- SHA-256 and perceptual hashing answer different questions.
- Technical authenticity does not establish the accuracy of a description.
- Forensics tools and AI support hypotheses; they do not replace evidence.
- Insufficient data is a legitimate analytical result.
- The scope of findings should follow the question, not the number of available tools.

## Mini-checklist

- [ ] I have defined the question and scope of analysis.
- [ ] I have separated authorship, provenance, context and rights to the material.
- [ ] I have retained the original file.
- [ ] I have calculated and recorded SHA-256.
- [ ] I have recorded the acquisition date and source.
- [ ] I am working on copies.
- [ ] I have checked tool limitations and false-positive risks.
- [ ] I have manually verified the results.
- [ ] I have looked for evidence contradicting my hypothesis.
- [ ] I have distinguished image copies from similar images.
- [ ] I have compared publication and indexing dates.
- [ ] I have inspected EXIF, IPTC, XMP and available provenance information.
- [ ] I have accounted for time-zone uncertainty.
- [ ] I have considered whether the file may have been recompressed.
- [ ] I have visually verified OCR output.
- [ ] I have also manually compared video frames, where applicable.
- [ ] I have checked the claimed public location against independent sources.
- [ ] I have separated observations from interpretations.
- [ ] I have recorded confidence levels and gaps.
- [ ] I have removed unnecessary data from the publication copy.
- [ ] I can explain the basis of every significant conclusion.
- [ ] I have concluded the analysis once I answered the question within the limits of available evidence.

## Documentation and tools

- [Sherlock](https://github.com/sherlock-project/sherlock) and [Maigret](https://github.com/soxoj/maigret) - profile matching mechanisms and limitations.
- [TinEye](https://tineye.com/) and [Google Lens](https://lens.google/) - verification of public images.
- [ExifTool](https://exiftool.org/) - tag and command documentation.
- [ImageHash](https://github.com/JohannesBuchner/imagehash) - local image comparison.
- [FFmpeg](https://ffmpeg.org/documentation.html), [Tesseract](https://github.com/tesseract-ocr/tesseract) - video analysis and OCR.
- [C2PA](https://c2pa.org/) - content provenance standard.
- [Forensically](https://29a.ch/photo-forensics/) - image analysis tools.
- [Geoportal](https://www.geoportal.gov.pl/), [OpenStreetMap](https://www.openstreetmap.org/) - public spatial data.

## Mental model

I do not measure the quality of OSINT by the number of accounts, images or coordinates found. I measure it by whether I can answer the question, identify the sources, rule out incorrect hypotheses and acknowledge what I do not know.

**A good analyst succeeds not by finding the most convincing match, but by being able to establish whether that match is more than a coincidence.**

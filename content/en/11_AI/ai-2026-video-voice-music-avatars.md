---
id: ai-2026-video-voice-music-avatars
title: "AI Video Without Guesswork - From Storyboard to Voice, Sound and Publication"
team: red-blue
domain: artificial-intelligence
section: ai-content-creation
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-ai
tags:
  [
    "ai",
    "generative-ai",
    "video-generation",
    "storyboard",
    "shot-list",
    "ffmpeg",
    "text-to-speech",
    "voice-cloning",
    "dubbing",
    "lip-sync",
    "whisper",
    "asr",
    "subtitles",
    "accessibility",
    "music-generation",
    "audio-mixing",
    "avatars",
    "deepfake",
    "social-engineering",
    "c2pa",
    "ai-act",
    "human-in-the-loop",
  ]
difficulty: medium
shortDescription: "A practical workflow for AI-assisted video production: scripts, storyboards, selective animation, voice synthesis, dubbing, subtitles, audio mixing, digital presenters, identity protection, provenance, and publication control."
updatedAt: "2026-12-01"
---

# AI Video Without Guesswork - From Storyboard to Voice, Sound and Publication

## Why I Am Writing This Note

In my previous note, I looked at how to create a consistent visual campaign without letting a model reinvent the product every time I generate an image.

Now imagine that I already have the images. The packaging is correct, the brand has its own visual identity, and a fictional barista appears in several campaign assets. I want to turn all of that into a short video.

I could upload the images to a video generator, describe an autumn morning, ask for a pleasant voice and some music, and hope everything comes together.

But what happens when the logo changes halfway through the clip? When the narrator takes longer to read the English translation than the Polish original? When the subtitles confidently display a discount code that does not exist? When an eight-second generation contains six good seconds and an unexpected transition at the end?

A still image has to be correct at one moment in time. A video has to remain correct across hundreds of frames, several audio tracks, and every language version.

**The problem is no longer just visual quality. It is continuity, timing, identity, and control over the final publication.**

I want to understand:

- How a brief becomes a script, storyboard, shot list, and timeline.
- When a video model is necessary and when ordinary camera movement is enough.
- How to preserve a product and character across moving frames.
- How TTS, voice cloning, ASR, dubbing, and lip-sync fit together.
- Why a transcription model can be confidently wrong.
- How to mix narration, music, and effects without losing intelligibility.
- What changes when a digital presenter represents a real person.
- Why provenance, consent, and publication approval are separate controls.

**My mental model: AI generates individual assets; the production workflow decides how those assets fit together and whether they are safe to publish.**

This note is based on Tomasz Turba's Narzędziownik AI 3.0 Revolutions, session 6, _Wideo, głos, muzyka i awatary_ (15 October 2026). The measurements and costs below come from the training demonstration, not my own benchmark. Model availability, rankings, prices, licensing terms, and legal developments are presented in their historical training context (primarily 14 October 2026). Code and templates marked as examples are my educational adaptations, not the original training scripts.

---

# The Video Is a Production Pipeline, Not a Prompt

I will continue with the fictional specialty coffee brand Palarnia Żuraw and its fictional barista Ola from the previous session.

The training demonstration produced a vertical commercial lasting 33.6 seconds, with Polish and English narration variants, music, sound effects, captions, and AI disclosure.

The important thing is not the final advertisement. It is how many different decisions had to be made before it could exist.

```text
                  BRIEF + BRAND KIT
                         |
                         v
                       SCRIPT
                         |
                         v
                    STORYBOARD
                         |
                         v
                     SHOT LIST
                         |
            +------------+------------+
            |            |            |
          IMAGES       VOICE        MUSIC
          VIDEO        DIALOGUE     EFFECTS
            |            |            |
            +------------+------------+
                         |
                         v
                  EDITING TIMELINE
                         |
                         v
                 CAPTIONS + MIXING
                         |
                         v
                 QUALITY + RIGHTS QC
                         |
                         v
                  HUMAN APPROVAL
                         |
                         v
                     PUBLICATION
```

A language model can help me write a script. An image model can create storyboard frames. A video model can animate a selected shot. An audio model can create a voice. FFmpeg can assemble these assets according to explicit timing.

None of those tools needs to be responsible for the entire project.

The division of responsibility matters. I define the brief, decide what passes quality control, and approve publication. I can automate much of the production in between without delegating those decisions blindly.

---

# Brief, Script, Storyboard and Shot List Are Different Things

These four documents answer different questions.

| Document   | Question it answers            | Example                                    |
| ---------- | ------------------------------ | ------------------------------------------ |
| Brief      | Why am I making this?          | Promote a seasonal coffee product          |
| Script     | What happens and when?         | Product reveal, spoken offer, end card     |
| Storyboard | What will each shot look like? | Six representative still frames            |
| Shot list  | How do I produce each shot?    | Source image, duration, motion, tool, cost |

A storyboard does not need to be an expensive video. A single representative image per shot allows me to verify the visual story before paying to animate it.

## A Reusable Video Brief

Here is my adaptation of the training workflow:

```yaml
project: autumn_coffee_short
brand: "Palarnia Żuraw"
fictional_brand: true
format: "9:16"
resolution: "1080x1920"
frame_rate: 30
target_duration_seconds: 34
channels: [shorts, reels]
message: "Seasonal specialty coffee edition"
references:
  product: references/packshot.png
  character: references/ola-character-sheet.png
  brand: brand.md
languages: [pl, en]
constraints:
  - preserve_product_label_and_logo
  - do_not_invent_product_claims
  - keep_music_separate_from_dialogue
  - reserve_space_for_captions
  - identify_fictional_brand_and_ai_content
approval: campaign_owner
```

I would keep offer terms in the approved brief rather than allow a language model to invent a discount or a shipping promise.

For this fictional campaign, the offer is a 15% discount with code `ŻURAW15`, ending on 31 October, and a 24-hour shipping promise. In a real campaign, those are facts that need business approval, not creative variables.

## A Short Video Needs a Job for Every Second

The presentation divides the advertisement into a hook, promise, proof, offer, and end card.

| Approximate time | Purpose                                        |
| ---------------- | ---------------------------------------------- |
| 0-3 s            | Give the viewer a reason to stop scrolling     |
| 3-13 s           | Establish the product and its value            |
| 13-20 s          | Introduce a concrete detail or demonstration   |
| 20-29 s          | Explain the offer                              |
| 29-34 s          | Leave the brand, offer, and disclosure visible |

I would not treat this as the only possible structure for a short. A tutorial or incident-awareness video has different objectives from an advertisement.

The useful lesson is that every section should have a purpose.

## The Word Budget Comes Before Voice Generation

A 30-second clip does not have room for a page of narration.

The training measured these speaking rates:

| Voice                   | Words | Measured speech duration | Words per second |
| ----------------------- | ----: | -----------------------: | ---------------: |
| Polish narrator         |    40 |                   20.7 s |             1.93 |
| English narrator        |    46 |                   21.9 s |             2.10 |
| Ola, generated dialogue |    12 |                    5.4 s |             2.23 |

The practical starting point is approximately two words per second for Polish advertising narration, with extra time for pauses. Around 55 words is a useful planning limit for 30 seconds, not a universal maximum.

```text
WORD BUDGET = AVAILABLE SPEECH TIME x MEASURED SPEAKING RATE
```

I subtract time reserved for dialogue, pauses, and the final silent card. I do not give every second of the video to the narrator.

The English narration in the training was longer even though it communicated essentially the same message. That is why localization needs timing decisions, not just translation.

## My Script Prompt

```text
Write a short vertical commercial based on the approved brief.

Target duration: 30-35 seconds.
Narration budget: at most 55 words, including room for pauses
and a separate speaking character.

Return a table with:
start time | end time | image/action | narration/dialogue |
sound | on-screen copy

Give the opening three seconds a clear purpose.
Keep the offer consistent with the brief.
Do not invent product claims or discounts.
Reserve four seconds for the closing card.
Use existing brand and character references.
Suggest three alternative opening hooks.

Do not generate any media yet.
```

The last instruction is deliberate. I want to review the plan before generation starts.

---

# Building a Timeline Before Generating Media

The case study uses six shots. The following table reconstructs the training timeline from its script and shot list (slides 14-16).

| Shot | Timeline    | Duration | Purpose               | Planned production                       |
| ---- | ----------- | -------: | --------------------- | ---------------------------------------- |
| A    | 0.0-5.8 s   |    5.8 s | Product by the window | Existing image, animated or camera move  |
| B    | 5.8-9.0 s   |    3.2 s | Label detail          | Horizontal movement on still image       |
| C    | 9.0-13.6 s  |    4.6 s | Coffee roasting       | Generated motion or still-image fallback |
| D    | 13.6-19.6 s |    6.0 s | Ola speaks            | Image-to-video with native dialogue      |
| E    | 19.6-29.6 s |   10.0 s | Offer                 | Slow zoom out from existing graphic      |
| F    | 29.6-33.6 s |    4.0 s | End card              | Programmatically rendered graphic        |

There is a useful distinction between the generation experiments and the delivered edit. The slide deck's overview describes four still-image camera moves, one generated speaking clip, and a closing card; the detailed shot list and timeline describe Kling clips for A and C as well. I keep both descriptions visible rather than assume the exact final asset selection without the original video and montage script.

The broader lesson does not change: I can use a shot list to compare expensive animation with a cheaper deterministic fallback.

```text
0.0     5.8   9.0    13.6     19.6          29.6  33.6
 |--- A --| B |-- C --|--- D ---|----- E ------|-- F --|
 product   logo roast   dialogue      offer      card
```

A shot list is also a machine-readable contract for an agent. It should contain the source asset, intended movement, target duration, chosen tool, expected cost, and review status.

Example CSV:

```csv
id,source,duration_s,operation,tool,review_status
A,window.png,5.8,push_in,ffmpeg,pending
B,label.png,3.2,pan_right,ffmpeg,pending
C,roasting.png,4.6,stirring_motion,video_model,pending
D,ola-start.png,6.0,spoken_dialogue,video_model,pending
E,offer.png,10.0,pull_out,ffmpeg,pending
F,endcard.png,4.0,fade_in,ffmpeg,pending
```

This is my illustrative production plan, not a claim that the training used exactly these filenames or operations.

---

# Five Ways to Make an Image Move

The amount of control depends on the information I supply at the beginning.

| Method                | Input                                   | Best use                              |
| --------------------- | --------------------------------------- | ------------------------------------- |
| Text-to-video         | Text description                        | Exploring a new scene                 |
| Image-to-video        | Approved starting frame                 | Product and character continuity      |
| First and last frame  | Two target frames                       | Controlled transitions and reveals    |
| Reference-based video | Product, character, or style references | Consistent visual identity            |
| Video-to-video        | Existing footage                        | Changing or editing an existing scene |

If I already have the correct product image, starting with a text-only prompt throws away valuable information.

```text
TEXT ONLY                   START FRAME + MOTION PROMPT
    |                                  |
    v                                  v
MODEL INVENTS SCENE          APPROVED INITIAL APPEARANCE
    |                                  |
    v                                  v
MODEL GENERATES MOTION       MODEL GENERATES MOTION
    |                                  |
    +--------------+-------------------+
                   v
             REVIEW EVERY SHOT
```

An initial image constrains the starting appearance, but it does not lock every subsequent pixel. A video generator can still change text, facial details, or the product's geometry.

**A reference reduces ambiguity; it does not eliminate the need for validation.**

## Camera Vocabulary

| Expression                     | Intended movement                         |
| ------------------------------ | ----------------------------------------- |
| `slow push-in` / `dolly in`    | Move toward the subject                   |
| `pull-out` / `dolly out`       | Reveal more context                       |
| `slow pan left` / `pan right`  | Rotate the view horizontally              |
| `tracking shot` / `truck left` | Move alongside the subject                |
| `orbit around the subject`     | Change the viewing angle around an object |
| `handheld, subtle shake`       | Simulate handheld footage                 |
| `locked-off camera`            | Keep framing stable                       |

I prefer one clearly described camera movement per short shot. If the person is already speaking and moving their hands, adding a rapid orbit, changing light, and a moving background may make the result harder to control.

---

# A Video Prompt Describes Change Over Time

For an image-to-video workflow, much of the visual description already exists in the starting frame.

I focus on:

- Subject and existing environment.
- Action and its sequence.
- Camera motion.
- Stable visual features.
- Exact dialogue, if needed.
- Audio conditions.

Here is an adapted prompt for the fictional barista:

```text
Use the supplied start frame of the fictional barista.
Preserve her face, apron, logo, counter and the existing composition.

She raises the cup slightly, looks toward the camera and speaks
in Polish with calm, natural delivery:
"Ta kawa pachnie morelą i miodem. Parzę ją w dripie, bez cukru."

Use a nearly stationary camera with a gentle forward movement.
Keep the light and background stable throughout the shot.
Natural steam above the cup.

Audio: dialogue and quiet cafe ambience only. No music.
Do not introduce a second shot, transition, extra person or new text.
```

I keep music separate because the final video needs one coherent soundtrack. If every generated clip includes its own background music, cutting between shots can create abrupt musical changes.

The instruction not to introduce a transition is a requirement, not proof that the model will obey it.

## What the Training Actually Found

The speaking clip was produced using a Nano Banana 2 start frame and Veo 3.1 Lite. The eight-second generation cost 0.598 USD, with a separate 0.039 USD cost for the start frame. The video generation took 56 seconds in the demonstration.

The model introduced an unexpected transition near the end. Around 7.6 seconds, two images overlapped, and the apron emblem and background changed. The actual dialogue had already finished at approximately 5.4 seconds.

The solution was not another expensive generation. The edit retained the first six seconds.

```text
GENERATED CLIP: 8 SECONDS
|----------- usable -----------|--- unwanted transition ---|
0                              6                           8
|---------- keep --------------|---------- discard --------|
```

The same principle applies to product shots. The presentation compared Seedance 2.0 Mini and Kling 2.6 using the same starting image and motion instruction.

| Model             | Cost for 5 s | Generation time | Observed trade-off                                                        |
| ----------------- | -----------: | --------------: | ------------------------------------------------------------------------- |
| Seedance 2.0 Mini |    0.972 USD |           122 s | Clearer camera motion, corrupted label text                               |
| Kling 2.6         |    0.903 USD |           197 s | Weaker motion, better preservation of large lettering, blurred fine print |

The training preferred Kling over Seedance for that comparison because changing the product name was worse than insufficient camera movement.

That is a much better decision criterion than asking which video looks more impressive.

**A model that scores higher on general visual quality can still be the wrong model for my particular asset.**

---

# Not Every Shot Needs a Video Model

If I want to slowly zoom out from a poster, I do not need a model to invent hundreds of frames. A normal video editor can move a viewport over the original picture.

This is often called the Ken Burns effect.

```text
APPROVED IMAGE
      |
      v
CROP + ZOOM + POSITION OVER TIME
      |
      v
VIDEO FRAMES

No generative re-creation of the product label.
```

Here is a reusable FFmpeg example adapted from the training's shot E. The input should already have a portrait aspect ratio and sufficient resolution.

```bash
ffmpeg -loop 1 -framerate 30 -i offer.png \
  -vf "scale=4320:7680,zoompan=z='1.12-0.12*on/299':x='iw/2-iw/zoom/2':y='ih/2-ih/zoom/2':d=1:s=1080x1920:fps=30" \
  -frames:v 300 -c:v libx264 -pix_fmt yuv420p -crf 16 \
  shot-E.mp4
```

This produces a ten-second clip at 30 frames per second, moving from 1.12x zoom toward the original framing. The enlarged working image is intended to make small camera movements smoother; it does not restore missing image detail.

I would check the crop and actual output instead of treating the command as a guarantee of perfect framing.

| Need                                   | Preferred approach                   |
| -------------------------------------- | ------------------------------------ |
| Slow zoom on an approved product photo | FFmpeg or editor                     |
| Horizontal movement across a label     | FFmpeg or editor                     |
| End card with exact text               | Pillow, HTML, or editor              |
| A person speaking naturally            | Video generation or recorded footage |
| Liquid pouring or machinery moving     | Video model or actual footage        |

Local rendering has a compute cost, but no additional video-generation API fee.

**I pay for generative motion only when motion inside the scene is the actual requirement.**

---

# Choosing Models by Task and Cost

The training presented an October 2026 snapshot of video models. I treat it as a historical comparison rather than a permanent recommendation.

| Tool family                        | Role discussed in the training                                       |
| ---------------------------------- | -------------------------------------------------------------------- |
| Veo                                | Native dialogue and audiovisual generation                           |
| Wan                                | Video generation, with local options in earlier open-weight versions |
| MiniMax / Hailuo                   | Character motion and facial expression                               |
| Seedance                           | Longer shots, reference workflows, video editing                     |
| Kling                              | Character motion, lip-sync and editing                               |
| Runway / Luma                      | Production and editing workflows                                     |
| LTX-2                              | Local open-weight video generation                                   |
| Leonardo, fal, Freepik, Higgsfield | Access to multiple models through platforms or APIs                  |

The Artificial Analysis snapshot used in the training showed MiniMax H3 and Seedance 2.5 separated by only one Elo point while their listed API prices were 4.80 and 34.12 USD per generated minute respectively.

That is not proof of equivalent quality for every task. It is evidence that aggregate ranking and price can diverge substantially.

I compare models on the same approved start frame, the same movement, and the same acceptance criteria. I count unsuccessful attempts as part of the production cost.

---

# The Editing Timeline Is the Source of Truth

The final short is built from independent tracks.

```text
VIDEO     [ A ][ B ][ C ][  D  ][       E       ][ F ]
VOICE     [ narrator   ][ Ola  ][ narrator      ]
MUSIC     [--------- duck beneath speech -----------]
EFFECTS   [rain][pour][bag]                       [cup]
CAPTIONS  [ text ][text][text ][ text ][ text ]
DISCLOSURE[--------------- AI label ----------------]
```

The exact timing comes from the script and measured audio. It should not be hard-coded independently in several unrelated files.

For a first video, an editor such as DaVinci Resolve, CapCut, Premiere or Descript may be the simplest solution. For ten language versions, I would consider a code-driven pipeline using FFmpeg, Remotion or an HTML-based rendering workflow such as HyperFrames.

The training assembled Polish and English variants, with and without burned-in captions, using a Python script of under 300 lines and FFmpeg. The reported montage ran in approximately three minutes on CPU. The original script is not part of the supplied slide deck, so I cannot reproduce its implementation or performance here.

## Basic Technical Inspection

Before combining clips, I need to know their duration, resolution, frame rate, and audio properties.

```bash
ffprobe -v error -show_format -show_streams -of json shot-D.mp4
```

I can extract frames for a visual contact sheet or individual inspection:

```bash
mkdir -p review
ffmpeg -i shot-D.mp4 -vf fps=2 review/frame-%04d.png
```

Sampling two frames per second is a quick review technique, not exhaustive validation. I inspect suspicious moments and critical text frame by frame in the original footage.

To retain the usable part of a clip:

```bash
ffmpeg -i shot-D.mp4 -t 6 -c:v libx264 -c:a aac shot-D-trim.mp4
```

I check the final audio boundary, because a visually correct cut can still truncate a syllable or create an audible discontinuity.

## Eight Things I Inspect in Generated Video

- Unrequested cuts, transitions or duplicated scenes.
- Hands, fingers and objects that change shape.
- Text, logo, pricing and product labels.
- Physical plausibility of steam, liquids, fabric and movement.
- Lip movement, pronunciation and intelligibility.
- Continuity of clothing, lighting and surroundings.
- Product identity and unapproved claims.
- Audio artifacts and unwanted generated music.

I do not approve a video simply because the opening frame looks correct.

---

# Voice Is a Separate Production Asset

I distinguish five operations that are often grouped under the term AI voice.

| Operation                          | Input                                | Output                                |
| ---------------------------------- | ------------------------------------ | ------------------------------------- |
| TTS (Text-to-Speech)               | Written text                         | Spoken audio                          |
| ASR (Automatic Speech Recognition) | Audio                                | Transcript and timestamps             |
| Voice cloning                      | Authorized voice references and text | Speech resembling the reference voice |
| Dubbing                            | Existing speech and target language  | Replacement dialogue                  |
| Lip-sync                           | Audio and visual footage             | Mouth movement aligned with speech    |

These operations solve different problems. A good translation does not automatically produce a good dub. A natural voice does not guarantee correct pronunciation. A correct audio file does not make the mouth movements match.

## Generate the Narration as a Whole

The training used Dialogue v3 with a library voice named George. One Polish generation produced 20.9 seconds of audio at a reported cost of 0.1346 USD. A five-second trial cost the same amount in that particular API workflow.

The full narration can be generated in one pass to maintain a coherent delivery, then split using timestamps obtained through ASR.

```text
APPROVED SCRIPT
       |
       v
TTS: COMPLETE NARRATION
       |
       v
ASR: WORD TIMESTAMPS
       |
       v
REVIEW + SEGMENT INTO PHRASES
       |
       v
PLACE PHRASES ON TIMELINE
```

This also avoids generating each sentence with a slightly different tone. But it depends on the pricing model and the voice service: I do not assume that every provider charges a fixed amount per request.

## Directing the Voice Without Reading the Directions Aloud

A speech model may interpret ordinary stage directions as words to pronounce. Some models support explicit expressive tags.

```text
[softly] Październik. Pierwsza kawa, zanim obudzi się miasto.
[pause] Jesienna edycja Palarni Żuraw.
```

Tags such as `[whispers]`, `[sighs]` or `[laughs]` are model-dependent. I check the documentation and listen to the result rather than assuming any text between brackets is a valid instruction.

Numbers should be written in the form I want to hear. For example, the Polish narration can say `piętnaście procent` while the approved visual copy shows `15%`.

I maintain a pronunciation glossary for product names, abbreviations, dates, and promotional codes. A name that sounds natural in Polish may be read very differently by an English voice.

---

# Voice Cloning - A Reusable Identity, Not Just Another Audio File

Voice cloning differs from selecting an ordinary synthetic voice from a library. The output is intended to reproduce characteristics of a particular speaker.

The training distinguishes instant and professional cloning:

| Property           | Instant clone                                     | Professional clone                                                                   |
| ------------------ | ------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Reference material | Short, clean sample; training example 1-2 minutes | Larger verified dataset; training guidance at least 30 minutes, preferably 1-3 hours |
| Preparation        | Usually quick                                     | Training and verification may take hours                                             |
| Quality            | Voice resemblance, potentially weaker intonation  | More faithful reproduction                                                           |
| Authorization      | Rights and consent required under provider terms  | Additional identity and ownership checks may apply                                   |

These are provider-specific examples, not technical minimums that apply to every cloning system. The presentation notes that ElevenLabs professional voice cloning requires the speaker to create and verify their own clone, rather than allowing somebody else to create it merely because they have permission.

For an ordinary marketing narrator, I may not need a clone at all. A licensed library voice is often a simpler production choice.

## The Security Perspective

A voice can function as an informal identity signal. People often trust a request because they recognize the speaker. AI weakens the reliability of that signal.

The same technology used for localization and narration can facilitate impersonation of executives, family members, or public figures.

I therefore treat recordings, voice models, access credentials and the ability to generate new speech as separate assets in the threat model. Access to a corporate voice model is not equivalent to access to an ordinary MP3.

---

# Dubbing Is a Timing Problem as Well as a Language Problem

A translated sentence can be longer than its original. It can require different pauses, emphasis, or pronunciation. If a speaking face is visible, the new audio also needs to fit the image.

The dubbing workflow presented in the training can be represented as follows:

```text
ORIGINAL AUDIO
      |
      v
TRANSCRIBE WITH TIMESTAMPS
      |
      v
CORRECT TRANSCRIPT AND TERMINOLOGY
      |
      v
TRANSLATE WITH TIMING CONSTRAINTS
      |
      v
SYNTHESIZE AUTHORIZED TARGET VOICE
      |
      v
ADJUST PHRASE LENGTH, TEMPO, PAUSES
      |
      v
LIP-SYNC OR TRANSLATED SUBTITLES
      |
      v
BILINGUAL HUMAN REVIEW
```

There are two broad ways to obtain synchronized speech.

| Approach         | Native audiovisual generation            | Separate lip-sync step                         |
| ---------------- | ---------------------------------------- | ---------------------------------------------- |
| Inputs           | Starting frame and dialogue instruction  | Existing visual and audio assets               |
| Advantage        | Speech and expression generated together | Independent control over voice and language    |
| Limitation       | Limited clip length and voice choice     | Additional artifacts around the mouth and face |
| Training example | Veo 3.1 Lite                             | Tools such as HeyGen, Hedra and sync.          |

In the English variant of the coffee short, the narrator was replaced, but Ola retained her original Polish speech with English subtitles. Replacing only the sound would have left the mouth movements in Polish.

That is a perfectly reasonable editorial decision. I do not need to use every available AI feature merely because it exists.

## Local Speech Workflows

When the source contains confidential information, local inference may be a more suitable architecture.

| Tool discussed in the session | Main role                                       |
| ----------------------------- | ----------------------------------------------- |
| faster-whisper                | Local transcription with timestamps             |
| Piper                         | Lightweight CPU text-to-speech                  |
| Kokoro                        | Compact speech synthesis                        |
| XTTS v2                       | Multilingual speech and voice cloning           |
| Fish Speech                   | Multilingual speech synthesis and voice cloning |

I verify the license of the actual model weights and selected voice, not just the source-code repository. In particular, a model being downloadable does not establish commercial-use rights.

---

# ASR - The Model Can Be Confidently Wrong

Automatic Speech Recognition turns audio into text. It can also provide the timing information needed to align subtitles and split narration.

The training used faster-whisper with the `small` model locally on CPU. Transcribing the Polish narration took approximately 7.4 seconds in that demonstration. The model was downloaded beforehand.

Here is my illustrative minimal implementation:

```python
import json
from faster_whisper import WhisperModel

model = WhisperModel("small", device="cpu", compute_type="int8")
segments, info = model.transcribe(
    "narrator-pl.mp3",
    language="pl",
    word_timestamps=True,
)

result = []
for segment in segments:
    result.append({
        "start": segment.start,
        "end": segment.end,
        "text": segment.text.strip(),
        "words": [
            {
                "word": w.word,
                "start": w.start,
                "end": w.end,
                "probability": w.probability,
            }
            for w in (segment.words or [])
        ],
    })

with open("transcript.json", "w", encoding="utf-8") as f:
    json.dump(result, f, ensure_ascii=False, indent=2)
```

The model may need network access for its initial download. For an offline environment, I prepare the dependencies and weights in advance and use an approved local model path.

The result gives me a transcript with timings, not an approved subtitle file.

## Confidence Is Not a Truth Score

The presentation documented several transcription failures:

| Approved wording | ASR output       |                       Reported confidence |
| ---------------- | ---------------- | ----------------------------------------: |
| Guji             | Gudzi            |                                      0.67 |
| świeżo palona    | Świeżopalona     |                                      0.93 |
| partiach         | partyach         |                                      0.58 |
| Z kodem ŻURAW 15 | Skodem żura w 15 | 0.95 / 0.87 for selected erroneous tokens |
| autumn edition   | autumn addition  |                                      0.57 |
| Parzę            | Parze            |                                      0.72 |

A confidence filter that only sends uncertain words for human review would have missed some of the important errors.

A discount code is especially problematic. A transcript can sound roughly correct and still contain a completely unusable code.

I separate the recognition problem from the synthesis problem. If ASR misspells a correctly spoken word, I correct the transcript. If TTS mispronounces it, I correct the voice generation or pronunciation instructions. Those are different fixes.

**A high-confidence transcript is a candidate for validation, not evidence that the underlying statement is correct.**

## WER - What Does the Metric Actually Measure?

Word Error Rate compares a reference transcript with a hypothesis.

```text
WER = (substitutions + deletions + insertions) / reference_word_count
```

For example, `fifteen percent` and `15%` may communicate the same meaning but create an apparent difference during token-based comparison.

The training measured WER before and after normalizing number representations:

| Recording        | Raw WER | Normalized WER |
| ---------------- | ------: | -------------: |
| Polish narrator  |   35.0% |          18.9% |
| English narrator |   21.7% |           7.1% |
| Ola's dialogue   |    8.3% |           8.3% |

The audio did not become more intelligible because the evaluation procedure changed. The comparison became more consistent with the intended meaning.

I keep the normalization rules identical between experiments and inspect critical tokens independently. One incorrect product name, payment amount, or discount code may be more consequential than several punctuation or spelling differences.

---

# Subtitles Are an Interface, Not Just a Transcript

A good subtitle has to be accurate, readable, synchronized and visible in the actual publishing environment.

The training references the Netflix timed text style guides as useful professional benchmarks:

| Parameter                        | Example benchmark          |
| -------------------------------- | -------------------------- |
| Characters per line              | Up to 42                   |
| Number of lines                  | Up to 2                    |
| Polish adult reading speed       | Up to 17 characters/s      |
| English (US) adult reading speed | Up to 20 characters/s      |
| Polish children's reading speed  | Up to 13 characters/s      |
| Cue duration                     | Approximately 5/6 s to 7 s |

These are style-guide reference values, not universal requirements for every social media platform.

The Polish short reached a maximum of 14.3 characters per second and the English short 17.2 in the training's measurement.

## Measure Reading Speed

```text
CPS = NUMBER OF CHARACTERS / DISPLAY DURATION IN SECONDS
```

For an illustrative caption containing 30 characters and displayed for two seconds, the reading speed is 15 characters per second.

If a caption exceeds the target, I can split it at a meaningful phrase boundary, extend the display time if appropriate, or revise the wording without changing its meaning.

## SRT and Burned-in Captions

An SRT file separates text from the video pixels.

```srt
1
00:00:00,400 --> 00:00:01,600
Październik.

2
00:00:25,000 --> 00:00:28,500
Z kodem ŻURAW15 masz 15% rabatu.
```

This is an illustrative two-cue file, not the complete transcript of the advertisement.

| SRT sidecar                                       | Burned-in captions                          |
| ------------------------------------------------- | ------------------------------------------- |
| Can be corrected without encoding the video again | Always visible in the rendered image        |
| Viewer or platform can select the track           | Exact appearance controlled by creator      |
| Useful for accessibility and platform indexing    | Useful for silent autoplay and social feeds |
| Platform controls presentation                    | Any correction requires another render      |

Where supported, I provide both an uncaptioned video with the corrected SRT and a version with visible captions.

For example, an FFmpeg build with the subtitles filter and suitable fonts can render a captioned variant:

```bash
ffmpeg -i short-pl.mp4 -vf "subtitles=short-pl.srt" \
  -c:v libx264 -crf 18 -c:a copy short-pl-captioned.mp4
```

I inspect Polish diacritics, font support, positioning, contrast and the resulting frame. This simple command does not automatically apply a brand-specific subtitle layout.

## Safe Areas in Vertical Video

A 9:16 video is not necessarily displayed as an unobstructed rectangle. Social platforms overlay account names, descriptions, buttons and playback controls.

The training's visual guide on slide 51 illustrates approximate occupied regions: 12% of the top, 20-25% of the bottom and 15% along the right edge.

```text
+-------------------+
| TOP UI            |
|-------------------|
|               | R |
| SAFE CONTENT  | I |
|               | G |
|   CAPTIONS    | H |
|               | T |
|-------------------|
| BOTTOM UI         |
+-------------------+
```

These percentages are planning aids, not platform specifications. I preview the actual video inside the intended app before publishing it.

---

# Localization Is More Than Translation

The English edition of the training advertisement exposes several different localization problems.

| Element                 | Decision                                                    |
| ----------------------- | ----------------------------------------------------------- |
| Brand                   | Preserve Żuraw, translate the descriptive word Roastery     |
| Pronunciation           | Review how the English narrator says the Polish brand name  |
| Date                    | Use a date format familiar to the target audience           |
| Coupon                  | Preserve the actual valid code; plan keyboard accessibility |
| Spoken character        | Original Polish dialogue with English subtitles             |
| AI disclosure           | Translate the label into the viewer's language              |
| Text inside the graphic | Re-render the asset if localized copy is needed             |

The discount code `ŻURAW15` is a useful example. An English-speaking user may struggle to type `Ż`. A campaign designed for multiple markets could use an approved ASCII code such as `ZURAW15`, but I cannot silently change an existing code in the subtitle and assume it works.

## Accessibility Is Part of Delivery

Captions are useful to deaf and hard-of-hearing viewers, people watching without sound, and audiences who do not speak the original language.

The session discusses WCAG 2.2 criteria 1.2.2 (prerecorded captions, level A) and 1.2.5 (prerecorded audio description, level AA), as well as Polish digital accessibility and European Accessibility Act implementation requirements.

Applicability depends on the organization, product, service and publication context. I verify the applicable legal requirements independently when producing regulated content.

Even when a specific accessibility requirement does not apply, I want meaningful information to be accessible without relying exclusively on sound or color. I check caption accuracy, contrast and whether significant non-speech sounds need to be described.

---

# Music Is Another Track, Not a Decoration Generated by Every Shot

The video generator should not decide the entire soundtrack. I want a single musical direction that survives cuts and supports the message.

I describe music using a few concrete variables:

- Purpose and duration.
- Genre and instrumentation.
- Tempo in BPM.
- Mood and intensity.
- Space for narration.
- Whether vocals are allowed.

Example prompt:

```text
Instrumental background for a calm autumn coffee advertisement.
Soft acoustic guitar, brushed percussion, restrained upright bass
and occasional piano notes. Around 84 BPM. Warm and intimate.
Keep the arrangement sparse enough for clear spoken narration.
No vocals, no dramatic transitions, no imitation of a named artist.
```

In the training, Music v1 produced a 60-second instrumental track, of which 33.6 seconds were used. The generation cost 1.046 USD and took 15 seconds. Music accounted for approximately 21% of the total reported generation spend.

The session suggests roughly 84 BPM for this relaxed example and 110-125 BPM as a starting point for more energetic edits. The correct tempo depends on the rhythm of the story.

## Music Tool Categories

The presentation discusses Suno, Udio, ElevenLabs Music, Google Lyria, Leonardo Music v1 and the local ACE-Step model family. Their availability, pricing, licenses and legal circumstances were a snapshot of October 2026.

I do not infer my rights from the fact that a provider has reached an agreement with a record label. The scope of training rights, rights in the resulting audio, subscription terms, and third-party claims are distinct issues.

A licensed stock-music library or a suitable local model may be more appropriate than a paid music generation for a small project. I compare the actual terms.

---

# Sound Effects Establish a Place Before I Explain It

A viewer can hear rain or a cup being placed on a wooden table before understanding anything about the brand.

The training generated four separate effects:

| Effect               | Generated duration | Reported cost | Timeline use     |
| -------------------- | -----------------: | ------------: | ---------------- |
| Gentle rain          |               10 s |     0.030 USD | Opening ambience |
| Coffee pouring       |                4 s |     0.012 USD | Product reveal   |
| Paper pouch movement |                2 s |     0.006 USD | Label shot       |
| Cup touching wood    |                1 s |     0.003 USD | Closing card     |

The total was 0.051 USD. The useful production decision was to make the effects independently, so I can place them, adjust their levels, trim them or remove them without regenerating the visual shot.

A good sound-effect prompt describes the event and acoustic perspective rather than a whole cinematic scene.

```text
A single ceramic cup gently placed on a wooden table.
Close, dry recording. No voices, music or additional impacts.
```

I listen for accidental music, unwanted voices, abrupt endings and unnatural reverberation.

---

# Audio Mixing - The Viewer Should Not Fight the Music

The narration, dialogue, music and effects need independent levels.

Turning the music down everywhere works, but it can leave the soundtrack unnecessarily quiet in gaps between speech. Ducking is a more flexible approach.

```text
VOICE -------------------------> FINAL MIX
   |                                ^
   v                                |
SIDECHAIN CONTROL                   |
   |                                |
   v                                |
MUSIC ---> CONTROLLED ATTENUATION ---+
```

When speech is present, a sidechain compressor reduces the level of the music. When speech stops, the music recovers gradually.

The training demonstrates FFmpeg's `sidechaincompress` with a threshold of 0.03, ratio of 8, attack of 20 ms and release of 400 ms.

Here is an adapted example for a pre-aligned narration track and a music track. The narration is split so it can control the compressor and still be included in the output mix.

```bash
ffmpeg -i voice.wav -i music.wav \
  -filter_complex "[0:a]asplit=2[voice][key];\
[1:a][key]sidechaincompress=threshold=0.03:ratio=8:attack=20:release=400[bed];\
[voice][bed]amix=inputs=2:duration=first:normalize=0[mix]" \
  -map "[mix]" -c:a pcm_s24le mix.wav
```

The actual attenuation depends on the signal levels and compressor settings. I do not assume that copying these parameters will always yield a particular reduction in decibels. I listen to the complete result and check for clipping.

## LUFS, True Peak and Normalization

These are different measurements.

| Measurement     | What I use it for                                 |
| --------------- | ------------------------------------------------- |
| Integrated LUFS | Perceived loudness over the complete program      |
| dBTP            | Estimated true peak of the reconstructed waveform |
| RMS             | Signal energy over a defined measurement window   |

The demonstration used a social-video target near -14 LUFS and a true-peak target below -1 dBTP. The raw mix measured -18.4 LUFS. After normalization it measured -14.3 LUFS. The encoded AAC peak reached -0.6 dBTP, illustrating why I need to remeasure after encoding rather than assume the peak target survived compression.

The -14 LUFS value is a production target for this use case, not the EBU R128 broadcast reference or a universal platform requirement.

I can inspect an exported file with FFmpeg:

```bash
ffmpeg -hide_banner -i short-pl.mp4 -vn \
  -af ebur128=peak=true -f null -
```

For a preliminary normalization pass:

```bash
ffmpeg -i mix.wav -af loudnorm=I=-14:TP=-1.5:LRA=11 \
  -ar 48000 normalized.wav
```

For precise repeatability I would use measured values in a two-pass loudness workflow, encode the delivery file, and measure that actual file again. The additional peak margin in this example is an adaptation, not a guarantee against codec overshoot.

**I validate the file that the viewer will receive, not merely the intermediate WAV.**

---

# Podcasts - The Transcript Can Become an Editing Interface

The same components work outside short-form video.

The training describes four useful applications: cleaning recorded speech, editing through a transcript, generating synthetic conversations from documents, and repurposing episodes into summaries and short clips.

```text
RECORDED EPISODE
       |
       v
CLEAN AUDIO + TRANSCRIBE
       |
       +--> EDIT THROUGH TRANSCRIPT
       +--> CHAPTERS AND DESCRIPTION
       +--> QUOTES AND SHORT CLIPS
       |
       v
REVIEW AGAINST ORIGINAL AUDIO
```

Tools such as Adobe Podcast Enhance and Descript can assist with noise, reverberation, and editing. NotebookLM Audio Overview represents another category: synthetic presenters discussing supplied documents.

I distinguish between cleaning a real interview and generating a conversation that never happened. If the voices belong to synthetic speakers, the listener should understand that distinction. I verify claims and quotations against the underlying documents before treating an AI-generated discussion as an educational source.

---

# Digital Presenters - What Exactly Am I Creating?

An avatar is not a single technology. The rights and security implications depend on whose face and voice are being used.

| Category            | Identity source                          | Main consideration                                   |
| ------------------- | ---------------------------------------- | ---------------------------------------------------- |
| Digital twin        | Recordings of a real person              | Explicit authorization and control over reuse        |
| Photo avatar        | A supplied image and speech              | Rights to the image and audio                        |
| Library avatar      | Licensed presenter provided by a service | Scope of platform license                            |
| Fictional character | Generated face and synthetic voice       | Transparency and possible resemblance to real people |
| Live avatar         | Interactive real-time presenter          | Authentication, privacy and real-time controls       |

The presentation contrasts these legitimate categories with impersonation of a person without authorization. Unauthorized impersonation is a major abuse scenario, but consent alone does not determine whether content meets the AI Act definition of a deepfake.

Ola is the fictional-character case. The production starts with a character sheet, creates an approved starting frame and animates the character's speech. There is no identified real barista whose likeness is intentionally cloned in the example.

The result still looks like a person endorsing a product, which creates a transparency problem if viewers interpret it as a genuine testimonial.

## Where I Would Use an Avatar

Recurring internal training, multilingual procedural explanations, frequently updated onboarding materials and prototype videos are sensible use cases.

I am much more cautious with crisis communication, executive statements, apologies, sensitive decisions and supposed customer reviews. Those contexts depend on trust in a real person's involvement, not merely efficient transmission of information.

I would not use a synthetic presenter to fabricate evidence that a real customer recommends a product.

---

# An Avatar Platform Is an Identity Security System

From a cybersecurity perspective, a digital twin of an executive is a sensitive production asset. A compromised account could turn legitimate communication tooling into an impersonation channel.

The training proposes questions for vendor selection that I translate into a control map:

| Area           | Control I want to verify                                                        |
| -------------- | ------------------------------------------------------------------------------- |
| Enrollment     | Identity verification and documented authorization from the subject             |
| Access         | Role-based access, SSO and restricted generation permissions                    |
| Approval       | Review of scripts before generating sensitive communications                    |
| Audit          | Logs showing who generated what and when                                        |
| Storage        | Encryption, data location, retention and deletion commitments                   |
| Training reuse | Contractual restrictions on using submitted recordings to train provider models |
| Provenance     | Available disclosure, watermarking and content-credential mechanisms            |
| Exit           | Deletion of source recordings, derived models and confirmation of removal       |

A provider's FAQ is not a substitute for enforceable contractual terms.

## Consent Should Be Specific Enough to Enforce

Permission to record an employee for a training video is not automatically permission to produce an unlimited synthetic version of that employee.

A consent and authorization record should cover:

```yaml
subject: identified_person
permitted_techniques:
  - video_avatar
  - voice_clone
purpose: internal_training
channels: [intranet, lms]
languages: [pl, en, de]
validity_months: 24
script_approval: required
prohibited_contexts:
  - political_endorsement
  - personal_testimonials
  - crisis_statements
revocation_process: documented
retention_and_deletion: contractually_defined
ai_disclosure: required_for_this_workflow
consent_evidence: signed_record_or_verified_recording
```

This is a planning checklist in YAML, not a legal contract. The training also discusses remuneration, processing location and rights after the collaboration ends. I would have the actual agreement and data-protection basis reviewed before enrollment.

The organization should be technically able to stop generation when authorization expires or is withdrawn. A written promise has limited value if the model remains accessible indefinitely.

---

# Rights, Consent and Transparency Are Separate Questions

A short video can involve several independent legal regimes.

The presentation identifies these categories in the Polish and EU context:

| Area                       | Legal reference discussed in the session                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------- |
| Likeness                   | Article 81 of Polish copyright law                                                          |
| Voice                      | Protection of personal interests under Articles 23 and 24 of the Civil Code                 |
| Performance                | Performers' rights, including Articles 85 and 86 of copyright law                           |
| Biometric data             | GDPR, particularly Article 9 when biometric data is processed to uniquely identify a person |
| Music and sound recordings | Copyright, related rights and applicable license terms                                      |
| Synthetic media disclosure | AI Act, particularly Articles 3(60) and 50                                                  |

These references are a map of topics from the training, not a determination that every law applies to every video. Not every voice recording or photograph constitutes special-category biometric data. The specific processing purpose and technical means matter.

## What Makes Something a Deepfake?

The training explains the AI Act definition through three cumulative elements:

```text
AI-GENERATED OR MANIPULATED IMAGE / AUDIO / VIDEO
                       +
RESEMBLANCE TO EXISTING PERSON, OBJECT, PLACE,
ENTITY OR EVENT
                       +
FALSE APPEARANCE OF AUTHENTICITY OR TRUTHFULNESS
                       |
                       v
             DEEPFAKE AS DEFINED BY AI ACT
```

The actual assessment depends on the legal definition and context. A fictional synthetic character is not automatically a statutory deepfake merely because it looks realistic.

Likewise, a real person's consent does not automatically remove an applicable disclosure obligation.

## Provider Marking and Publisher Disclosure

The presentation discusses Article 50 of the AI Act in terms of two separate responsibilities: machine-readable marking by providers of applicable synthetic-content systems and disclosure by deployers of deepfakes. It identifies 2 August 2026 as the general application date for these transparency requirements and describes specific transition provisions and treatment of artistic or fictional works.

I treat the dates and evolving legislative references in the deck as historical training information, not independently verified current law. Before relying on them for an actual compliance decision, I check the consolidated regulation, transitional provisions, applicable guidance and any exceptions.

Useful primary references for that verification include:

- [Regulation (EU) 2024/1689 (AI Act)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [Regulation (EU) 2016/679 (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

A platform can also impose its own rules independently of statutory requirements. The session discusses YouTube and TikTok disclosure mechanisms for realistic synthetic content. I check the platform's current publication policy when uploading the video.

For the fictional coffee campaign, the chosen transparency measures were an AI label throughout the video, a closing notice identifying the fictional brand, and disclosure in the publication details.

---

# C2PA - Provenance Is Not the Same as Truth

The most useful provenance experiment in the presentation is not about detection accuracy. It is about what happened to the original metadata during ordinary production.

The original Veo clip contained a signed C2PA manifest identifying Google as the signer and recording generative creation and application of a SynthID watermark.

After FFmpeg assembly, the final short no longer contained that original C2PA manifest.

```text
ORIGINAL GENERATED CLIP
   |-- signed C2PA manifest
   |-- embedded watermark (reported by manifest)
   |
   v
TRIM + COMPOSITE + RE-ENCODE
   |
   v
FINAL VIDEO
   |-- original C2PA manifest absent in training example
   |-- watermark survival not established by manifest absence
   |-- visible disclosure retained in rendered pixels
```

The point is not that all editing necessarily destroys all provenance information. A provenance-aware editor may retain or establish a new manifest. Other workflows may strip it.

An embedded watermark is also different from a signed manifest. The training describes SynthID as a signal embedded in content and designed to withstand some modifications. I do not assume it survived a particular edit without testing.

A valid signature can establish certain assertions and aspects of a provenance chain. It does not prove that the event depicted in the video happened in reality.

I preserve original assets and manifests where appropriate and maintain a separate project record. Visible disclosure remains important because a viewer may never inspect the metadata.

---

# Deepfakes - I Verify the Request, Not the Face

The presentation discusses AI-enabled payment fraud, emergency impersonation and fake investment advertisements. One case involves a worker at Arup in Hong Kong who authorized transfers after a fraudulent video meeting in 2024.

The important security lesson is that the video call itself should not be treated as sufficient authentication for a financial transaction.

```text
UNEXPECTED REQUEST FOR MONEY, DATA OR ACCESS
                      |
                      v
DOES THE REQUEST FIT AN AUTHORIZED PROCESS?
                      |
                      v
VERIFY THROUGH A SEPARATE TRUSTED CHANNEL
                      |
                      v
REQUIRED APPROVALS / TRANSACTION CONTROLS
                      |
              +-------+-------+
              |               |
            VALID          UNVERIFIED
              |               |
              v               v
     NORMAL PROCEDURE     STOP + ESCALATE
```

I use a known contact number, not a number supplied inside the suspicious message. High-risk transfers require appropriate independent approval. I treat artificial urgency and requests for secrecy as reasons for additional scrutiny.

For family or organizational verification, an agreed secondary method can help, but a reusable secret is not a replacement for transaction authorization and independent verification.

Visual or audio anomalies can support suspicion. Automated detectors can also produce false positives and false negatives. My security process must work even when the impersonation looks and sounds convincing.

In the context of Polish investment scams, the training points to [CERT Polska's incident reporting service](https://incydent.cert.pl/) and the Bezpiecznie w sieci service in mObywatel.

**A convincing face or familiar voice is not an authorization mechanism.**

---

# Production Costs - Count the Rejected Generations Too

The training reports 4.95 USD for 14 API calls made during the session's video production and experiments. Previously generated images from session 5 were not included in that total.

| Asset category                      |        Reported expenditure or rate |
| ----------------------------------- | ----------------------------------: |
| Kling experiments for shots A and C |                       2 x 0.903 USD |
| Seedance comparison                 |                           0.972 USD |
| Veo dialogue                        |                           0.598 USD |
| Two new starting images             |                       2 x 0.039 USD |
| Polish and English narration        |         Approximately 2 x 0.135 USD |
| Additional narration trial          |             Approximately 0.135 USD |
| Music                               |                           1.046 USD |
| Four sound effects                  |                           0.051 USD |
| Local transcription and montage     | No additional API generation charge |

The rounded line items reproduce the reported expenditure approximately. The original manifest would be the authoritative record of exact charges.

The deck attributes around 68% of expenditure to four video generations and 21% to music.

I care about the cost of the approved output, not merely the advertised price of an individual generation. A cheap model that requires many failed attempts may be more expensive overall.

## My Source Register

A production record needs enough information to answer later questions about where an asset came from, what it cost, and why it was allowed to be used.

```yaml
asset_id: shot-D
asset_type: synthetic_dialogue_video
source: references/ola-start.png
provider: Leonardo
model: Veo 3.1 Lite
generated_on: "2026-10-14"
reported_cost_usd: 0.598
generated_duration_s: 8
selected_duration_s: 6
identity: fictional_character
prompt_file: prompts/shot-D.txt
license_evidence: to_be_verified_and_archived
original_manifest: retain_if_available
review:
  unexpected_transition: removed_in_edit
  pronunciation: verify_against_script
  disclosure: required_by_project_brief
  approval: pending
```

This example adapts the training's generation details while leaving legal evidence and approval as unresolved fields. I would not mark a license as verified simply because I know the provider and subscription type.

For real projects I preserve the plan and terms applicable at the time of generation, prompt, source files, costs, review result and asset identifier. I also distinguish my right to use music commercially from any permission to claim exclusivity or register it in Content ID systems.

---

# A Reusable Production Folder

The training includes a starter pack with separate brief, script, shot list, source register and publication checklist. I would organize my own implementation along these lines:

```text
video-project/
├── brief-video.md
├── brand.md
├── script.md
├── shotlist.csv
├── references/
│   ├── packshot.png
│   └── character-sheet.png
├── prompts/
├── assets/
│   ├── original/
│   ├── video/
│   ├── voice/
│   ├── music/
│   └── effects/
├── captions/
│   ├── transcript.json
│   ├── short-pl.srt
│   └── short-en.srt
├── manifest.json
├── sources.md
├── review.md
├── scripts/
│   ├── transcribe.py
│   └── render.py
└── out/
    ├── short-pl.mp4
    ├── short-en.mp4
    └── loudness.json
```

The code-driven workflow is an optional production approach. I do not need to write an agent to create my first video.

When I automate it, I want one authoritative timeline, explicitly approved references, per-asset validation, a generation budget enforced outside the prompt, a limited number of retries and a publication approval gate.

An agent should not publish a file merely because rendering succeeded.

---

# Practical Exercise - One Short, Two Language Versions

I want to take an approved product or educational topic and turn it into a 30-45 second video.

The source exercise requires a vertical MP4, subtitles, a list of assets and a quality-control record. I extend it into a two-language workflow to practice the localization problems covered in the session.

## My Process

First, I define one message and an audience. I prepare a brief, an approved script and a storyboard. I plan approximately 55-80 words for a 30-45 second short, adjusting the budget to actual measured speaking time.

Next, I decide which two or three shots genuinely require generated motion. I use existing still images, deterministic camera moves and a rendered end card for the remaining shots.

I generate or record narration, select licensed music and prepare two or three relevant sound effects. I transcribe the audio and correct the text against the approved script.

Then I align the shots, captions and sound. I export a 1080 x 1920 video at the selected frame rate, check intelligibility and measure the final loudness and peaks.

For the second language, I review brand pronunciation, timing, captions, offer terms, graphic copy and disclosure separately. I do not assume the first language's timeline is suitable without changes.

Finally, I complete the source register, verify rights and authorization, and obtain approval before publication.

A no-paid-API version is also possible using approved existing images, camera movement in a local editor, properly licensed speech and music assets, and local transcription.

## My Acceptance Checklist

- [ ] The opening three seconds have a clear purpose.
- [ ] The message and any offer agree with the approved brief.
- [ ] There are no unwanted transitions or duplicated objects.
- [ ] The product, logo and important text remain consistent.
- [ ] Names, dates, numbers and pronunciation have been reviewed.
- [ ] Captions are correct and synchronized.
- [ ] Reading speed and safe areas have been checked.
- [ ] The final encoded file passes the chosen loudness and peak targets.
- [ ] AI disclosure is visible where required or chosen for transparency.
- [ ] Audio and visual asset rights are documented.
- [ ] Required permissions for real people's likenesses and voices are documented.
- [ ] Source register and final approval are complete.

The exercise is not complete when the video looks good in an editor. It is complete when the delivery file passes these checks.

---

# Common Pitfalls

- Asking a video generator for a whole commercial instead of planning individual shots.
- Paying for video generation before reviewing a storyboard.
- Treating all camera movement as a task for generative AI.
- Assuming a correct start frame guarantees a correct end frame.
- Choosing a visually impressive clip despite corrupted product information.
- Allowing every clip to generate unrelated background music.
- Writing a narration script without a word and time budget.
- Assuming voice tags work identically across every TTS model.
- Replacing dialogue without considering visible mouth movements.
- Accepting ASR output solely because confidence is high.
- Comparing WER using inconsistent normalization rules.
- Treating captions as a literal transcript without readability constraints.
- Placing the discount or disclosure underneath platform UI.
- Translating words without localizing dates, pronunciation and on-screen graphics.
- Normalizing an intermediate audio file but never checking the final AAC export.
- Assuming a paid AI plan resolves all commercial music rights.
- Treating consent to a recording as permission to create a digital twin.
- Believing consent automatically removes synthetic-content disclosure obligations.
- Assuming provenance metadata survives every edit.
- Using a familiar voice as sufficient authorization for a sensitive transaction.
- Ignoring failed generations when calculating the project budget.

---

# Good Practices I Want to Keep

- Define a brief and acceptance criteria before any generation.
- Use still-image storyboards to review visual decisions cheaply.
- Separate the product's identity from the motion I want to create.
- Use deterministic editing for motion that does not require new scene content.
- Inspect generated video across its full duration.
- Keep narration, music and effects as separate editable tracks.
- Generate coherent speech and use reviewed timestamps for segmentation.
- Validate critical names and numbers against an approved source.
- Check subtitle reading speed and the actual publication interface.
- Treat each language version as a separately reviewed deliverable.
- Measure the final encoded audio and preserve appropriate peak headroom.
- Document provider terms, asset provenance and generation costs.
- Protect access to real-person avatar and voice models as sensitive capabilities.
- Verify high-risk requests through an independent channel.
- Keep human approval as a real control with the ability to reject publication.

---

# My Mental Shortcut

Before producing another AI video, I want to ask myself six questions:

```text
1. WHAT AM I TRYING TO SAY?
       one message, approved script, timing

2. WHAT MUST REMAIN THE SAME?
       identity, product, logo, claims

3. WHAT REALLY NEEDS GENERATIVE MOTION?
       action inside the scene vs ordinary camera movement

4. WHAT MUST THE VIEWER HEAR AND READ?
       clear speech, corrected captions, controlled soundtrack

5. WHO OR WHAT AM I REPRESENTING?
       rights, identity, authorization, transparency

6. WHAT EVIDENCE DO I HAVE BEFORE PUBLISHING?
       final file checks, sources, costs, consent, approval
```

This is the same mental model I used for image generation, extended into time, sound and identity.

The model is allowed to create motion, speech or music. It is not allowed to redefine what the product is, what the brand promises, or what a real person has authorized.

---

# One Sentence I Want to Remember

**A good AI video is not one impressive generation; it is a sequence of controlled decisions about what moves, what stays true, what the viewer hears, and what I can verify before publishing.**

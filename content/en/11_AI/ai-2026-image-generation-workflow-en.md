---
id: ai-2026-image-generation-workflow
title: "AI Images Without Guesswork - From Visual Brief to Finished Asset"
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
    "image-generation",
    "prompt-engineering",
    "visual-brief",
    "image-editing",
    "inpainting",
    "outpainting",
    "reference-images",
    "brand-consistency",
    "comfyui",
    "ai-agents",
    "mcp",
    "content-credentials",
    "c2pa",
    "ai-act",
    "copyright",
    "human-in-the-loop",
  ]
difficulty: medium
shortDescription: "A practical approach to AI image creation: visual briefs, references, composition, lighting, precise editing, consistent campaigns, agent workflows, cost control, print preparation, and responsible publishing."
updatedAt: "2026-11-02"
---

# AI Images Without Guesswork - From Visual Brief to Finished Asset

## Why I Am Writing This Note

There is a trap in AI image generation that is surprisingly easy to fall into.

I type: _“Create a professional coffee advertisement.”_ A beautiful image appears. I look at it and think it is almost what I wanted. So I make a correction. Then another. And another. After a dozen attempts, the image still looks good, but the packaging has a different logo, the label contains made-up text, and the vertical version leaves no room for a headline.

The problem is not necessarily the model.

**The problem is that I never told it which decisions it could make on its own and which details were untouchable.**

I want to treat image generation as a design process, not a lottery for attractive pictures. I should be able to plan the result, preserve consistency across files, recognize errors, fix one detail without rebuilding everything, and prepare an asset for publication.

To do this, I need to understand:

- The difference between a visual brief and an image prompt.
- Why a reference image can do more work than three additional paragraphs.
- How composition, camera position, lighting, and depth of field influence the result.
- When to regenerate and when to edit only part of an image.
- How to preserve a product, character, and visual identity across formats.
- How to control an agent using an image API.
- What can break during export, upscaling, and printing.
- What to verify before using an image in advertising.

**My mental model: the model generates pixels; the human defines what a correct result looks like.**

---

# The Process Comes Before the Image

Imagine a small specialty coffee roastery. The company already has its packaging and needs an autumn campaign: a website banner, an Instagram post, and a story. All three assets must show _the same product_, not three similar-looking packages invented by a model.

My workflow looks like this:

```text
BUSINESS NEED / GOAL
        |
        v
   VISUAL BRIEF
        |
        v
 PRODUCT AND BRAND REFERENCES
        |
        v
    IMAGE PROMPT
        |
        v
 GENERATE VARIATIONS
        |
        v
  SELECT + EDIT
        |
        v
 TEXT LAYOUT + QUALITY CONTROL
        |
        v
 EXPORT + PUBLISH
```

Generation is only one step. The biggest time savings often happen _before_ I run a model for the first time: when requirements and reference assets are already clear.

If I cannot describe a correct result, I cannot validate it. I can only say whether I like it.

Those are two entirely different things.

## A Brief Is Not a Prompt

A **brief** describes the purpose, audience, deliverables, constraints, and acceptance criteria of the project. A **prompt** translates those requirements into a specific scene and visual instructions.

The brief answers: _Why, for whom, where will it appear, what must be present, and what must never change?_

The prompt answers: _What will be visible, where is the camera, where does the light come from, how are objects arranged, and what should the final image feel like?_

Here is a reusable `brief.md`:

```yaml
project: autumn_coffee_campaign
goal: promote_a_limited_edition_in_the_online_store
audience: home_specialty_coffee_buyers
channels:
  website: "16:9"
  instagram_post: "4:5"
  instagram_story: "9:16"
product:
  name: "Palarnia Żuraw - Etiopia Guji"
  reference: "references/packshot.png"
brand:
  primary: "#1F3D36"
  secondary: "#F2E8D5"
  accent: "#C56B3A"
mood: "quiet, misty autumn morning"
must_have:
  - original_packaging_and_label
  - readable_product_name
  - negative_space_for_a_headline
must_not_have:
  - modified_logo_or_weight
  - invented_product_claims
  - third_party_logos
copy:
  headline: "JESIENNA EDYCJA"
  subtitle: "ETIOPIA GUJI · ŚWIEŻO PALONA"
approval: "project_owner_before_publication"
```

The distinction matters: package color, product name, label, and logo are **constants**. Background, time of day, props, camera angle, and aspect ratio are **variables**.

A consistent campaign starts by defining which parts of the image are not negotiable.

---

# What the Model Invents When I Leave Gaps

Start with an extremely short prompt:

```text
Coffee advertisement.
```

The output will probably involve coffee. But I have not specified whether it should be a café, cup, bag of beans, illustration, or an advertisement for an imaginary company.

Now add a little detail:

```text
A bag of specialty coffee on a wooden table in a cozy cafe,
autumn mood, professional product photography.
```

That is better, but the actual product still has no identity. The model may invent a brand, package weight, country of origin, tasting notes, or marketing slogan. It might even print a design instruction such as `sans serif` onto the label as if it were product copy.

**An image can look convincing while communicating completely fabricated information.**

That is especially important for product images. Attractive packaging is not the same as accurate packaging.

Two controls make a significant difference:

1. Provide the actual packshot or label as a reference.
2. Specify exactly what must remain unchanged.

Even then, I validate the result. Reference images guide generation; they are not a guarantee of pixel-perfect preservation.

For prices, promotion terms, legal text, and detailed typography, I prefer a traditional editor or programmatic text overlay. These elements should not depend on the model painting letters as pixels.

---

# Anatomy of a Useful Image Prompt

I do not need a magic list of tags such as `masterpiece, 8k, ultra quality`.

I prefer to write a short photography brief. A photographer would not know what to do if my only instruction was “make it professional.” I need to describe the scene.

I divide the prompt into **seven fields, followed by concise constraints**.

| Field             | What I control                      | Example                                         |
| ----------------- | ----------------------------------- | ----------------------------------------------- |
| Subject           | What appears and must remain intact | Coffee pouch from a reference image             |
| Setting           | Surroundings, time, props           | Oak table beside a window on an October morning |
| Composition       | Placement and negative space        | Pouch in left third, open area on right         |
| Camera            | Angle, focal length, aperture       | `eye level, 50 mm, f/2.8`                       |
| Lighting          | Direction, softness, color          | Soft window daylight from the left              |
| Style and palette | Medium and visual identity          | Natural photography, green, cream, copper       |
| Text              | Exact words, location, typography   | `"JESIENNA EDYCJA"` on the right                |
| Constraints       | What must not change or appear      | No new copy, preserve original label            |

The order primarily helps **me** maintain and iterate on the prompt. The model considers the complete instruction; rearranging a few sections is not magic.

## A Complete Prompt

```text
Lifestyle product photograph for an autumn campaign of a Polish
specialty coffee roastery.

Subject: Use the exact coffee pouch from reference image 1.
Preserve the pouch shape, logo, label layout, product name,
all letters, and colors as in the reference.

Setting: A light oak table by a window on a misty October morning.
Place a white ceramic V60 dripper and a glass server next to the pouch.
Add a few dry maple leaves as subtle props.

Composition: The pouch stands upright in the left third of the image,
facing the camera. Leave the right half calm and uncluttered as
negative space for a headline.

Camera: Eye level, 50 mm lens, f/2.8, shallow depth of field,
focus on the product label.

Lighting: Soft diffused daylight coming from the window on the left,
gentle shadows and warm highlights.

Color palette: Bottle green, cream, copper, natural oak.
Style: Realistic, natural, unretouched product photography.

Do not invent new branding, packaging details or product claims.
Do not add any text outside the original label.
```

I deliberately leave out the headline. The empty space is reserved for a later text overlay so I can change the headline without generating the photograph again.

Instead of “professional photo,” I give the model technical parameters that describe the visual outcome.

## Why English Can Be Practical

Many image models understand English photographic vocabulary and spatial instructions particularly well. English text can also tokenize differently, sometimes more efficiently than its Polish equivalent.

But this is not a universal rule. Token counts and generation quality depend on the tokenizer and model. I do not assume that Polish always costs twice as many tokens or that English always produces better images.

If an image contains Polish copy, I inspect every character regardless of the language used in the prompt.

**I use the language that works best for the particular model and task, not a ritual that cannot be questioned.**

---

# Composition - Where I Want the Viewer to Look

A beautiful image is useless as an advertisement if the main product is in the wrong place.

Composition determines what people notice first and whether the asset works in its intended layout.

Useful expressions:

```text
rule of thirds              # position elements along a three-part grid
centered composition        # center the subject
negative space on the right # reserve space for typography
leading lines               # direct the viewer's attention
close-up                    # show the subject close
wide shot                   # include more of the surroundings
```

**Negative space** is not a missing element. It is a deliberate area for a headline, CTA, price, or interface component.

If I want the heading on the right, I should not place the main product there and hope the text somehow fits.

## Camera - Same Object, Different Meaning

| Prompt expression                        | Intended visual effect              |
| ---------------------------------------- | ----------------------------------- |
| `eye level, straight-on, 50 mm`          | Neutral, natural product view       |
| `camera directly above, top-down, 35 mm` | Overhead flat-lay composition       |
| `low angle, 24 mm wide lens`             | Strong perspective and emphasis     |
| `85 mm portrait lens`                    | Often flattering facial perspective |
| `100 mm macro, shallow depth of field`   | Close-up detail                     |
| `f/1.8, shallow depth of field`          | Strong background blur              |
| `f/8, everything sharp`                  | More of the scene in focus          |

These are **visual hints**, not proof that the generator simulates an actual lens and camera correctly. Models may ignore an unusual angle or generate physically inconsistent optics.

For example, a low-angle view of a package resting on a table can be surprisingly hard to generate. Flat lays and macro details are often easier to describe precisely.

## Lighting - Change the Mood Without Changing the Product

Lighting is one of the most underrated prompt variables. The same packaging can feel ordinary, cozy, dramatic, or premium depending on how it is illuminated.

```text
large soft window light, overcast, low contrast
```

Soft window light produces gentle transitions and a calm mood. Useful for catalog and lifestyle images.

```text
hard direct sun through blinds, crisp striped shadows
```

Hard sunlight produces sharp shadows and stronger character.

```text
golden hour backlight, warm rim light, glowing steam
```

Golden-hour backlight creates warmth and mood, especially around transparent objects or steam.

```text
low-key, one narrow spotlight, deep black background
```

Low-key lighting helps build a more dramatic, premium visual style.

What matters is not merely the name of the effect, but whether the direction of highlights, shadows, and reflections is physically plausible. If light is supposed to come from the left, objects should not cast unexplained shadows in conflicting directions.

---

# Style - I Name a Technique, Not an Adjective

“Beautiful illustration” does not tell the generator very much. A named technique and medium make the visual direction easier to reproduce.

| Desired style     | Useful prompt                                                 |
| ----------------- | ------------------------------------------------------------- |
| Flat vector       | `flat vector, geometric shapes, no gradients, thick outlines` |
| Linocut           | `two-color linocut print, carved texture, uneven ink`         |
| Clay illustration | `3D clay render, matte plasticine, soft global illumination`  |
| Watercolor        | `loose watercolor, wet-on-wet, visible paper grain`           |
| Natural photo     | `photographic, natural light, unretouched look`               |

If a campaign is intended to use linocut illustrations, I preserve that decision across every asset. Otherwise, one post might look like watercolor, the next like a 3D render, and the third like a stock photograph.

**A consistent visual medium is part of a brand, not a random styling option.**

One technical distinction: asking a raster generator for a “flat vector” look does not automatically create an editable vector file. If I need SVG or production-ready paths, I use a tool or workflow that actually produces and validates vector geometry.

---

# References - I Show the Model Instead of Describing Everything

A reference image can resolve ambiguity that would take multiple paragraphs to explain.

I think of references in three groups:

```text
WHAT?          HOW?          WHERE?
  |              |              |
PRODUCT        STYLE        COMPOSITION
REFERENCE    REFERENCE       SKETCH
  |              |              |
  +--------------+--------------+
                 |
                 v
          IMAGE GENERATION
```

**Product reference:** the real packaging, logo, label, or object. This is the source of truth for its appearance.

**Style reference:** a visual example showing texture, linework, color relationships, or medium.

**Composition reference:** a rough sketch describing where elements belong. A basic drawing with rectangles can outperform a very long paragraph about relative positions.

If a service supports several references, I label their roles explicitly:

```text
Reference image 1: original coffee packaging. Preserve identity.
Reference image 2: composition layout. Follow object positioning.
Reference image 3: lighting and color style. Do not copy its objects.
```

The number of supported images, how strongly they influence output, and how image order is interpreted vary by model and platform.

The important lesson is not to memorize one provider's current limit. It is to **separate product identity, style, and composition**.

## A Seed Is Not a Substitute for a Reference

A random seed can help reproduce an output when the model, weights, sampler, settings, and environment are sufficiently stable. It does not guarantee that a branded product or person remains identical when I change prompts or models.

For real consistency, I preserve the underlying product reference, the brand kit, and a reusable prompt block. Seeds can assist reproducibility, but they are only one part of it.

---

# Iteration - Change One Thing at a Time

When a result is nearly correct, restarting from scratch often creates new problems.

I prefer a controlled loop:

```text
BASE PROMPT
     |
     v
3-4 VARIATIONS
     |
     v
CHOOSE THE STRONGEST
     |
     v
CHANGE ONE VARIABLE
     |
     v
COMPARE AGAINST BRIEF
     |
     +---- acceptable? ---- YES ---> EDIT DETAILS
     |
     NO
     |
     v
NEXT CONTROLLED ITERATION
```

If I change composition, lighting, camera, and copy in one attempt, I lose the ability to tell which change improved or degraded the result.

I also record enough information to reproduce the outcome:

```yaml
asset_id: autumn-banner-v03
model: selected-image-model
prompt_file: prompts/hero-v03.txt
references:
  - references/packshot.png
  - references/layout.png
aspect_ratio: "16:9"
seed: 184209
changes_from_previous:
  - softer_window_light
review_status: pending
```

When the image is already around 90% of what I need, I usually switch from full generation to targeted editing.

That is not a mathematical threshold. It is a useful working rule.

---

# Image Editing - Change Only What Needs Changing

An image does not need to be regenerated simply because one prop or a small background detail is wrong.

I distinguish four common operations:

| Operation              | Purpose                                           |
| ---------------------- | ------------------------------------------------- |
| Inpainting             | Change a selected part of an image                |
| Outpainting            | Extend the canvas beyond its original borders     |
| Background replacement | Place a subject in a different scene              |
| Object removal         | Remove unwanted elements and reconstruct the area |

Each operation has a risk: the model may change more than requested.

## Inpainting - My Default for Local Corrections

Imagine a coffee photo where the package and lighting are perfect, but the ceramic dripper needs to become a moka pot.

I mask the original dripper and use:

```text
Edit the reference image.

Keep the coffee pouch, label, table, camera framing, lighting,
shadows, and all other objects unchanged.

Change only the masked area:
replace the white ceramic V60 dripper with a small aluminum moka pot,
in the same position and at a similar scale.

Do not add text, people, logos, or other objects.
```

The key phrase is **“change only”**, combined with a clear description of what must stay fixed.

I still review the entire frame after editing. Some tools regenerate the whole output internally even when the interface lets me select a small region.

## Outpainting - Extend the World Beyond the Frame

Outpainting helps when I have a good image but need a wider or taller composition.

Example:

```text
Extend the scene to the right to create a 16:9 canvas.
Continue the same wall, window light, tabletop, and perspective.
Keep the original central image unchanged.
Leave the new area uncluttered for the headline.
```

It is a powerful tool for changing layout, but it cannot always reconstruct information that never existed. I check perspective, duplicated objects, texture discontinuities, and lighting.

## Background Replacement - Watch Shadows and Reflections

Replacing the background may look easy until I inspect the contact shadows.

A package originally photographed on a glossy table might retain an inappropriate reflection after the background changes to matte wood. A warm light source might no longer match a cool studio background.

When replacing a background, I inspect:

- Contact shadows under the subject.
- Direction and softness of the lighting.
- Reflections on packaging and nearby surfaces.
- Perspective and camera height.
- Color spill from the original environment.
- Edge quality around hair, glass, and translucent materials.

A believable background replacement is not just a clean cutout.

## How I Check What the Model Changed

If I need to compare two outputs, I can use a pixel difference image.

```python
from PIL import Image, ImageChops

before = Image.open("before.png").convert("RGB")
after = Image.open("after.png").convert("RGB")

if before.size != after.size:
    raise ValueError("Both images must have the same dimensions")

difference = ImageChops.difference(before, after)
difference.save("difference.png")
```

This is not a perfect semantic validation system. Compression, slight shifts, color conversion, or resizing can produce differences even when the scene appears the same.

But it is an excellent way to find unexpected changes outside the intended editing region.

For more precise review, I align the images, preserve original dimensions, and compare the areas outside the edit mask separately.

---

# Brand Consistency Is a List of Things the Model Must Not Invent

When creating a campaign, I separate the **brand kit** from individual scene instructions.

The brand kit defines what is constant:

```text
BRAND KIT
  |
  +-- logo and label
  +-- approved product packshot
  +-- color palette (HEX)
  +-- typography
  +-- visual style
  +-- character reference, if any
  +-- prohibited modifications
```

The actual campaign prompts describe what changes: background, lighting, camera position, headline, and format.

A simple `brand.md` might look like this:

```yaml
brand_name: "Palarnia Żuraw"
palette:
  green: "#1F3D36"
  cream: "#F2E8D5"
  copper: "#C56B3A"
product:
  canonical_packshot: "references/packshot.png"
  canonical_label: "references/label.png"
  preserve:
    - logo
    - package_shape
    - weight
    - product_name
    - label_text
visual_rules:
  - natural_photography
  - calm_composition
  - no_third_party_logos
```

This prevents a common failure: one banner contains the right product, but the next one has a slightly different logo or label because the model invented it again.

I also distinguish between a visual imitation and a technically verified asset. A model can approximate an existing logo without reproducing its exact geometry.

For critical branded elements, compositing the real logo or label onto the final image is often more reliable than asking a generator to redraw it.

## The Same Character Across Different Scenes

Consistent human characters are harder than consistent simple objects.

A good character sheet includes:

```text
Front view | three-quarter view | profile | full-body view
```

I describe stable identity features, such as:

- Hairstyle and hair color.
- Distinctive facial details.
- Accessories, glasses, or piercings.
- Clothing or uniform.
- Proportions and recurring visual features.

Then I keep a reference sheet with neutral lighting and a plain background.

Example:

```text
Use the same fictional barista as in reference image 1.
Preserve facial proportions, freckles, hairstyle, nose piercing,
and apron design.

Place the character behind a coffee counter holding the product.
Change only the pose, location, and lighting.
```

Even with references, I should expect some variation. More examples are not always better; irrelevant or contradictory references can confuse a model.

A specialized character identity workflow or carefully maintained reference sheet can improve consistency.

---

# I Decide the Format Before Generating

Aspect ratio is part of composition, not just an export setting.

| Format | Typical use                                 | Example resolution |
| ------ | ------------------------------------------- | ------------------ |
| 16:9   | Website hero, presentation, video thumbnail | 1920 × 1080        |
| 1:1    | Square social post, catalog                 | 1080 × 1080        |
| 4:5    | Vertical feed post                          | 1080 × 1350        |
| 9:16   | Story, short vertical video cover           | 1080 × 1920        |

These are example dimensions, not permanent universal platform requirements.

Cropping a finished 16:9 scene into 9:16 can destroy the intended layout, cut off the product, or remove the headline.

The correct approach is to adapt the **composition** for each destination while keeping the product and brand references constant.

```text
ONE BRAND + ONE PRODUCT
          |
    +-----+-----+
    |     |     |
   16:9  4:5   9:16
    |     |     |
  BANNER POST  STORY
```

Consistency does not mean the exact same image cropped three times. It means recognizable identity across three deliberately composed assets.

---

# Choosing a Tool - I Am Not Looking for One Winner

A leaderboard can be useful, but it rarely tells me which tool is best for _my task_.

Different tools optimize for different things: visual quality, typography, character consistency, editability, API access, speed, cost, privacy, or licensing.

## Tool Categories

| Workflow                        | Examples                                  | What I use it for                               |
| ------------------------------- | ----------------------------------------- | ----------------------------------------------- |
| Conversational image creation   | ChatGPT, Gemini, Copilot                  | One-off graphics and quick edits                |
| Multi-model platforms           | Leonardo, Higgsfield, Krea                | Comparing models and batch workflows            |
| Visual exploration              | Midjourney                                | Moodboards, illustration, artistic direction    |
| Typography and vector workflows | Ideogram, Recraft                         | Posters, icons, vector-oriented assets          |
| Commercial image workflows      | Adobe Firefly, Getty offerings            | Cases requiring particular licensing assurances |
| E-commerce                      | Photoroom, Canva                          | Product cutouts and storefront materials        |
| Local execution                 | ComfyUI with compatible image models      | Sensitive data and reproducible pipelines       |
| Upscaling                       | Topaz, Magnific, model-specific upscalers | Larger outputs and print preparation            |

The models, subscription conditions, prices, reference limits, and commercial terms change. I verify them at the time of use instead of treating a particular ranking as permanent.

I ask:

_Does this tool support my references, format, required editing operations, privacy needs, license, and budget?_

That is more useful than asking which model is “the best.”

## Local Generation with ComfyUI

Local image generation makes sense when I cannot send pre-release products, confidential documents, or sensitive photographs to an external service.

ComfyUI builds workflows as a graph of connected nodes.

```text
PROMPT / ENCODING
       |
       v
 MODEL + SAMPLER <--- SEED / STEPS / GUIDANCE
       |
       v
 LATENT / DECODE
       |
       v
 IMAGE OUTPUT
       |
       v
 SAVE / UPSCALE / POSTPROCESS
```

Actual nodes vary by model and workflow. A local setup can also include masks, ControlNet-like controls, LoRA adapters, multiple references, and custom upscalers.

I check hardware compatibility, RAM or VRAM requirements, model licenses, and local storage needs before installing large model files.

Local execution has genuine advantages:

- Data can stay on the device.
- I can version workflows and model files.
- I control seeds and sampling settings.
- I can repeat experiments without a per-image cloud API charge.
- I can build a reproducible image pipeline.

But local does not automatically mean perfectly deterministic, secure, or free. Compute, electricity, maintenance, dependencies, and license restrictions still exist.

It is also worth distinguishing **local inference** from a desktop application that silently calls a remote API. Only the former keeps the actual inference workload local.

---

# A Graphic Agent - From One Prompt to a Repeatable Process

A good agent should not simply generate more images until it gets lucky.

I want a process that reads project requirements, uses the right references, performs a bounded number of operations, checks results, and leaves behind a trace of what happened.

## Example Agent Workflow

```text
READ BRIEF.MD + BRAND.MD
           |
           v
VALIDATE REFERENCE ASSETS
           |
           v
CREATE PROMPTS FOR EACH FORMAT
           |
           v
GENERATE CANDIDATES
           |
           v
VISUAL + TEXT REVIEW
           |
       +---+---+
       |       |
      PASS    FAIL
       |       |
       |       v
       |   ONE CONTROLLED EDIT
       |       |
       +-------+
           |
           v
COMPOSE FINAL TEXT
           |
           v
EXPORT + RECORD COSTS
           |
           v
HUMAN APPROVAL
```

The agent should have an explicit termination condition. Otherwise it may keep trying corrections and consume credits without improving the asset.

## Instructions That Actually Help an Agent

I would store a skill-like instruction file along these lines:

```markdown
# Graphic Campaign Assistant

## Purpose

Create consistent campaign assets from an approved visual brief,
brand kit, and reference files.

## Required inputs

- brief.md
- brand.md
- approved product reference images
- target format specifications

## Before generation

- Validate that all required files exist.
- Do not invent missing product information.
- If the source product or label is missing, stop.
- Preserve brand colors and product identity.

## Generation

- Produce a bounded set of candidate images.
- Keep the product block unchanged across prompts.
- Change scene and composition only as required by the format.

## Quality control

- Compare every visible word against the approved copy.
- Review logos, package details, product color, and lighting.
- Check for added objects, visual artifacts, and unintended changes.
- If an image is mostly correct, prefer a localized edit.

## Limits

- Maximum two correction attempts per asset.
- Maximum campaign budget: 3 USD.
- Stop if the budget cannot be enforced reliably.

## Output

- Final images by format.
- Prompts, model names, and reference versions.
- Actual and estimated generation costs.
- Quality-control findings.
- Human approval status.
```

The exact budget is only an example. The lesson is to define **an actual boundary**.

A written instruction such as “do not spend more than $3” is not enough if the API or orchestration layer has no hard spending control. I should enforce limits in code where possible and track cumulative usage.

## MCP Is Not Always the Full API

An MCP server may expose only a subset of a platform's native capabilities.

For example, a provider could support multiple reference images, advanced masks, or batch generation in its REST API while its MCP tool exposes only a simple generate action.

I therefore check three things:

1. What the service supports in its native API.
2. Which operations the MCP server exposes.
3. What scopes, credentials, and actions an agent can actually access.

If MCP lacks a needed capability, I may use a direct API call or a dedicated CLI tool rather than assuming the feature does not exist.

I keep API keys out of prompts and logs. I use environment variables or an appropriate secret store.

A complete run should produce a trace showing the requested operation, model, cost, asset identifier, and validation outcome-without exposing credentials or unrelated private data.

---

# Text on Images - The Smallest Letters Can Cause the Biggest Errors

The most impressive-looking image can still fail because of one incorrect letter.

Model-generated text has improved significantly, but I do not trust it blindly, especially when it contains:

- Polish characters.
- Brand names and product codes.
- Prices or discounts.
- Units and quantities.
- Legal disclaimers.
- Long paragraphs.
- Dense tables or charts.

I choose the technique according to the text's importance.

| Text type                       | Preferred approach                                 |
| ------------------------------- | -------------------------------------------------- |
| Short decorative headline       | Generator may be sufficient after review           |
| Brand name on an approved label | Original label or carefully verified reference     |
| Price or discount               | Programmatic overlay or editor                     |
| Legal disclaimer                | Traditional typography with validation             |
| Long explanatory copy           | HTML, SVG, layout editor, or code                  |
| Detailed data labels            | Structured charting rather than raster imagination |

A very useful technique is to generate **the scene without copy**, then add text in HTML/CSS, SVG, or a layout editor.

```text
IMAGE GENERATOR --> BACKGROUND IMAGE
                           |
APPROVED COPY + FONTS -----+
                           |
                           v
                    FINAL COMPOSITION
```

In a code-driven workflow, a browser renderer such as Playwright can screenshot an HTML composition. Changing a discount from 10% to 15% becomes a text edit, not another image-generation operation.

## An Infographic Is Not Just an Illustration

A generative model may draw a convincing infographic with icons, bars, and labels while inventing the underlying values.

I distinguish between:

- A decorative visual explaining a broad concept.
- A diagram requiring accurate relationships.
- A chart representing actual measurements.

For the last two, I use structured source data and tools that preserve exact labels and values.

**A plausible chart is not evidence that the chart is correct.**

---

# Resolution, Upscaling, and Printing

Good-looking images on a phone can fail badly when printed at large scale.

I need to understand the difference between **pixel dimensions** and **physical output size**.

## Pixels, PPI, and Real Size

A digital image has a finite width and height in pixels.

The print size depends on the selected pixels-per-inch value:

```text
print width in inches = pixel width / PPI
print height in inches = pixel height / PPI
```

For example, a 3000 × 2400 pixel image at 300 PPI produces an approximate 10 × 8 inch print.

For material viewed closely, around 300 PPI is a common target. Large posters viewed from farther away may tolerate lower effective resolution, depending on the printer, substrate, and viewing distance.

Merely changing the DPI/PPI metadata does not add actual image detail.

Upscaling can help, but generative upscaling may invent textures or alter small print, labels, and faces. I compare the upscale with the original reference, especially around critical product details.

## Preparing a File for a Print Shop

Before exporting, I verify:

- Final physical dimensions.
- Effective pixel resolution.
- Bleed and trim area.
- Safe margins for text and logos.
- Required color profile.
- File format requested by the print shop.
- Whether fonts and vector objects need to be embedded or outlined.
- Whether a proof is required.

For example:

```text
FINAL DESIGN SIZE
      |
      +-- BLEED: artwork extends beyond cutting edge
      |
      +-- TRIM: intended final cut line
      |
      +-- SAFE AREA: keep important text inside
```

The printer may require a specific ICC profile and CMYK workflow. I do not blindly convert files to a generic CMYK profile; I ask what production specification they use.

AI can help prepare layout drafts, but final print geometry, text, bleed, and color handling need deterministic checks.

---

# Licensing, Likeness, and Authenticity - Final Checks Before Publishing

Generating an image does not automatically grant unlimited rights to everything depicted in it.

I separate several questions:

_May I use the tool commercially?_

_Did I have the right to upload the reference assets?_

_Does the output contain someone else's protected work, logo, or likeness?_

_Would the advertisement mislead the audience?_

_Is an AI disclosure or technical mark required?_

These are different issues. One checkbox cannot solve all of them.

## Tool Licensing

Before relying on a generator, I check the terms of the **specific plan**:

- Commercial-use rights.
- Public or private visibility of generations.
- Whether prompts and files may be used to improve models.
- Data retention and subcontractors.
- Indemnity or other third-party claim provisions.
- Restrictions on uploaded references.
- Differences between web-app, API, and model-weight licenses.

A paid subscription is not a universal guarantee of confidentiality or copyright clearance.

## People and Trademarks

Using a real person's photo as a reference raises likeness, privacy, and potentially personal-data questions.

A commercially useful output may still be unlawful to publish if it imitates a real person or uses their image without an appropriate legal basis.

The same goes for logos and names. A generated brand name may coincide with a real trademark even when the model invented it without being asked.

I examine both the prompt **and the output**.

A fictional character is easier to manage than a synthetic endorsement apparently coming from a real person, but I still check whether the result closely resembles someone identifiable.

## Advertising Must Remain Truthful

I can change the backdrop, season, props, and photographic mood without necessarily changing what is being sold.

But I should not use image generation to invent product capabilities, false certifications, fabricated reviews, or misleading physical properties.

A useful rule:

**The scene may be fictional. The claims about the real product must remain true.**

## Disclosure, AI Act, and Content Credentials

I distinguish **technical provenance** from **disclosure to the audience**.

```text
AI IMAGE CREATION
       |
       +--> TECHNICAL PROVENANCE
       |      metadata / content credentials / watermark
       |
       v
PUBLICATION DECISION
       |
       +--> Is disclosure legally required?
       +--> Could the asset mislead people about authenticity?
       +--> Are likeness, intellectual-property, and advertising rules satisfied?
       |
       v
AUDIENCE
```

C2PA Content Credentials can provide signed information about content provenance and editing history. Their presence does not prove that the depicted scene really happened, and their absence does not prove an image was not AI-generated.

Social platforms may preserve, remove, or reinterpret metadata.

AI Act disclosure obligations depend on the relevant actor, content, and specific legal conditions. Not every AI-assisted illustration or product advertisement has the same labeling requirements. Realistic synthetic or manipulated depictions that meet the regulation's deepfake conditions deserve particular attention.

A visible label such as `AI-generated` may be a sensible transparency choice in some contexts, but it cannot legalize an unauthorized likeness or a misleading claim.

I record publication decisions for assets where the legal or reputational stakes justify it.

---

# Human in the Loop - Publication Cannot Be a Blind “Approve”

A model can create a visually excellent result and still make a mistake that a human should catch.

That is why I treat review as part of production, not as optional polish.

My validation process separates technical checks from editorial judgment:

```text
GENERATED ASSET
       |
       v
TEXT AND BRAND VALIDATION
       |
       v
VISUAL ARTIFACT REVIEW
       |
       v
PRODUCT CLAIMS / RIGHTS REVIEW
       |
       v
FORMAT AND EXPORT CHECK
       |
       v
HUMAN APPROVAL
       |
       v
PUBLISH
```

The reviewer should be able to reject the output, request a correction, and prevent publication.

A basic acceptance record:

```yaml
asset_id: AUTUMN-STORY-03
format: "9:16"
product_reference_checked: true
label_verified: true
copy_verified: true
artifacts_reviewed: true
rights_reviewed: true
disclosure_decision: reviewed
approved_by: campaign_owner
approval_status: approved
```

An agent can detect many issues and reduce manual work. It cannot make the human responsible for publication disappear.

---

# Practical Exercise - One Campaign, Three Assets

I want to turn the ideas into a small project instead of merely memorizing prompt vocabulary.

The challenge is simple: create a coherent campaign for the same product in three formats.

The finished set should contain:

- A 16:9 website banner with space for a headline.
- A 4:5 feed post with a different composition.
- A 9:16 story using the same product and brand identity.

## My Process

First, I prepare one product packshot, a visual brief, and a brand kit.

Then I write a base prompt whose product block never changes. I generate a few variants and choose the strongest one.

Next, I create separate compositions for all three aspect ratios. I use the reference images and consistent brand colors rather than stretching or arbitrarily cropping a single image.

I correct small errors with localized editing. I add critical text outside the generator.

Finally, I inspect each image, compare labels and claims against the source material, and export the required versions.

The exercise is complete only when I can explain **why the three files belong to the same campaign** and **which controls prevented the model from changing the product**.

---

# Common Pitfalls

These are the mistakes I want to catch early:

- Writing “professional, cinematic, 8K” instead of describing the scene.
- Starting generation without defining the actual product and brand requirements.
- Allowing the model to invent package details, names, or product claims.
- Treating a reference image as a pixel-perfect guarantee.
- Changing several prompt variables at once and losing track of what helped.
- Regenerating an entire image to correct one small object.
- Ignoring unintended changes outside an edit mask.
- Assuming a seed alone will maintain a consistent character.
- Cropping a wide image into a story and losing the intended composition.
- Treating realistic-looking numbers or diagrams as accurate data.
- Expecting a raster “vector style” image to behave like an editable SVG.
- Believing that a local workflow has no security, license, or maintenance concerns.
- Assuming that MCP exposes everything available in a provider's API.
- Letting an agent retry indefinitely without hard cost controls.
- Publishing generated text without checking every important character.
- Confusing image upscaling with recovery of genuine detail.
- Sending artwork to print without checking bleed, margins, and color profiles.
- Assuming a paid plan automatically resolves commercial rights and confidentiality.
- Believing a C2PA signature proves that a depicted event actually occurred.
- Treating a human approval button as meaningful review when nobody verifies the result.

---

# Good Practices I Want to Keep

- Start with a one-page visual brief before writing a generation prompt.
- Keep approved reference assets separate from generated variants.
- Describe subject, setting, composition, camera, light, style, and text explicitly.
- Keep stable product and brand blocks identical across campaign prompts.
- Use a simple composition sketch when spatial placement matters.
- Make one meaningful change per iteration.
- Record model, prompt, references, generation settings, and version.
- Prefer local edits once the overall image is good enough.
- Compare edited outputs against the original when preservation matters.
- Generate backgrounds and add business-critical text separately.
- Choose output proportions before composing the scene.
- Evaluate tools by task, reference support, cost, privacy, and license-not hype.
- Define agent iteration limits, budgets, validation steps, and stop conditions.
- Keep API secrets outside prompts and logs.
- Check generated output for factual claims, rights, and misleading content.
- Maintain appropriate technical provenance and disclosure decisions.
- Review print specifications with the printer.
- Require an identifiable human owner to approve publication.

---

# My Mental Shortcut

When I start an AI graphics project, I ask myself five questions:

```text
1. WHAT MUST STAY THE SAME?
      product, label, logo, identity

2. WHAT MAY CHANGE?
      scene, light, camera, composition

3. HOW WILL I CONTROL THE RESULT?
      references, structured prompt, edit mask

4. HOW WILL I KNOW IT IS CORRECT?
      text, brand, visual and legal checks

5. HOW WILL I DELIVER IT?
      aspect ratio, pixels, typography, print/export
```

That changes the entire process. I stop chasing a lucky result and start designing a repeatable workflow.

A model can be exceptionally good at creating pictures. But it does not know my customer's exact packaging, which product claims are legally valid, or what the printing company expects unless I supply and verify those constraints.

The most useful skill is not remembering a hundred “secret” prompt words.

**It is knowing what information the model needs, what it may improvise, and what I must verify myself.**

---

# One Sentence I Want to Remember

**Good AI graphics are not created by asking a model for something beautiful; they are created by defining what must remain true, controlling what may change, and checking the result before anyone sees it.**

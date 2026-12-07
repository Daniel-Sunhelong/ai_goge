---
name: editorial-cover
description: >-
  Design high-impact, restrained international conceptual top covers and posters for
  long-form articles (X Articles 5:2 1983x793, WeChat Official Account 2.35:1,
  Xiaohongshu 3:4 1242x1660, Substack, YouTube, podcasts) across 24 curated deep-thought
  visual styles. Use when the user provides an article, draft, or topic and asks for a
  top cover, poster, or cover prompt.
---

# Editorial Cover

Transform any long-form article, essay, or topic into a restrained, thought-provoking international top cover where visual metaphor, negative space, composition, and (optional) integrated typography work as one unified visual statement.

> **Core Boundary**: Top covers are **purely conceptual and editorial** — keep covers restrained, thought-provoking, and free of cartoon mascots unless the user explicitly asks for one.

## Workflow

1. **Smart Intake, Headline Packaging, Creative Ideation & Interactive Selection**:
   - **If the user pastes an article, draft, or notes**:
     - **Headline Packaging (Zero-Friction Trigger)**: If the article/file **already has a clear title** (e.g., a `# Title` heading), **respect it silently and do NOT ask the user to pick a new title** (avoid redundant questions!). Only apply the **6 Headline × Cover Packaging Rules** below to propose 3 title candidates when: (a) the user explicitly asks to write/improve titles, (b) the input is an untitled draft/notes, or (c) distilling a ≤ 2-line short hook for a Xiaohongshu `3:4` cover.
     - Use the **Visual Creativity Engine** below to pitch **2–3 distinct, cliché-free visual concepts** (1 sentence each).
   - **If style, concept, or platform ratio is unspecified**:
     - Read [styles-catalog.md](./references/styles-catalog.md) and [platform-catalog.md](./references/platform-catalog.md).
     - Recommend **4 distinct, best-matching styles** from the 24-style catalog with a 1-line rationale each (covering varied visual tones rather than 4 similar styles), **and explicitly let the user know they can view all 24 styles (`看全部风格`) or pick any `#1–24` / custom style freely**.
     - Ask the user in one concise step to pick: (1) Creative Concept, (2) Visual Style (#1–24 or custom), and (3) Platform / Aspect Ratio & Text Mode (default **wordless** for X Articles `5:2`; **bold short title** for Xiaohongshu `3:4`; wordless or short title for WeChat `2.35:1`).
   - **If the user already specified topic, style, and ratio**: skip questioning and proceed directly.

2. **Active Style & Creative Calibration from the Reference Gallery**:
   - Lock strictly to the chosen style from [styles-catalog.md](./references/styles-catalog.md), obeying its exact **Craft** and **Guardrail** (element limits & anti-over-rendering fence).
   - **ALWAYS consult** [reference-library.md](./references/reference-library.md) and **open/inspect 1–2 matching reference images** inside `./references/style-gallery/` for the chosen style before drafting the final image prompt.
   - Study how those real references achieve **visual wit, composition rhythm, negative space, lighting, and texture**, then fuse that exact craft and creative sensibility with the user's article content.
   - **Rule of thumb**: Absorb the *visual craft, restraint, and clever metaphor technique* from the reference images; invent a **100% original subject and scene** tailored to the user's article (never copy the reference's literal objects).
   - **Brand-Name Boundary**: Keep **style descriptions** 100% free of brand/creator names. However, when the **article's subject itself is a specific AI tool or tech product**, clean minimalist brand marks are allowed (see **AI Product & Brand Mark Rules** below).

3. **Output**:
   - If the host environment has an image generation tool, generate the cover directly at the requested (or closest supported) aspect ratio with clean crop margins for exact target dimensions.
   - If the user asks for a prompt only, output a clean single-style prompt (never dump the entire 24-style catalog).

---

## Headline × Cover Packaging Rules (6 Universal Principles)

Apply these 6 universal rules whenever proposing article titles or distilling short cover text (for Xiaohongshu `3:4` / WeChat `2.35:1`):
1. **Concrete Facts Over Empty Adjectives**: Use specific numbers, timeframes, real artifacts, or measurable outcomes; **ban** empty hype words (e.g., "ultimate", "mind-blowing", "game-changing", "最强", "颠覆", "震撼", "干货满满").
2. **Clear Over Clever**: The reader must grasp what the article is about and why it matters to them within **1 second** — never write cryptic literary riddles.
3. **Counter-Intuitive Contrast & Curiosity Gap**: Create a sharp expectation mismatch (setup vs. twist, small effort vs. big result, or challenging common wisdom) that compels the click.
4. **Hit Existing Pain or Desire**: Name the exact bottleneck or aspiration already on the reader's mind instead of lecturing them.
5. **Human Voice & Slippery-Slide First Line**: Write like speaking directly to a smart friend; **ban** corporate buzzwords ("empower", "ecosystem", "synergy", "赋能", "抓手", "生态", "矩阵"). Open a curiosity gap without spoiling the ending.
6. **Headline & Cover Must Complement, Never Duplicate**: Let the cover deliver the visual metaphor and the headline deliver the factual/verbal hook. Never paste the full long article title verbatim onto the cover; when a platform needs on-cover text (`3:4` Xiaohongshu or `2.35:1` WeChat), distill a punchy ≤ 2-line short hook that plays off the main headline.

---

## Visual Creativity Engine (3-Stage Master Art-Direction Protocol)

Never just tell the model to "be creative" and settle for literal illustration or first-reaction clichés. Every cover concept MUST pass this **3-Stage Master Art-Direction Protocol** before generation:

### Stage 1 — The Visual Punch (Stop the Scroll)
Find the article's sharpest conflict, paradox, or counter-intuitive truth and compress it into **one unmistakable visual collision** that hits the brain in under 1 second:
- **Tension & Juxtaposition**: Place opposing forces in direct visual dialogue (e.g., frantic chaos vs. calm order, tiny individual vs. monumental system).
- **Visual Pun & Object Substitution**: Swap a predictable symbol with an unexpected everyday object that triggers an instant "aha!" (e.g., an hourglass whose lower bulb grows into a tree for compounding).
- **Extreme Scale Shift**: Magnify an invisible mental state into monumental architecture, or shrink a vast system onto one tabletop controlled by one calm hand.

### Stage 2 — The Story Appeal Hook (Create a Curiosity Gap)
A great top cover **never explains or spoils the whole article** — it plants a deliberate **curiosity gap** (like a single unexplained anomaly or a decisive moment) that compels the reader to ask *"What is happening here?"* and click:
- **Decisive Moment**: Freeze the 0.1 second *before* or *during* transformation (hand resting on a single approval switch, pulling a lever, stepping across a threshold).
- **Article-Native Anchor**: Extract one concrete, unexpected metaphor or detail already written inside the user's article so the image feels custom-built rather than stock art.

### Stage 3 — Ruthless Subtraction (Make It Unforgettable)
Audit the conceived scene and **delete every element that does not directly serve the core idea**:
- Ask of every object: *"If I remove this, does the metaphor still land?"* If yes, remove it. Preserve generous anti-dopamine negative space.
- **Anti-Cliché Blacklist**: Unless explicitly requested, ban generic AI tropes:
  - AI / Tech ≠ glowing blue brain or generic humanoid robot head.
  - Ideas ≠ floating lightbulb above a head.
  - Wealth ≠ flying bills or plain piles of gold coins.
  - Growth ≠ plain red upward arrow chart.
  - Anxiety ≠ person holding their head in despair.

---

## Core Design Rules

### 1. Wordless vs. Integrated Typography
- **X Articles (`5:2`)**: Default to **wordless pure-metaphor artwork** so the image breathes above the article headline and never risks text artifacts.
- **Xiaohongshu (`3:4`, `1242×1660` / `1080×1440`)**: Default **WITH crisp, high-contrast short title text** (≤ 2 lines, instantly readable in a dual-column mobile feed) while keeping our restrained international aesthetic; place title & core subject safely inside the **vertically centered `1:1` safe zone** (top & bottom ~12%–15% clear).
- **When text IS requested**: Typography must be spatially integrated (architectural monolith, stage backdrop, structural wall, or disciplined Swiss grid) — never pasted on as a flat afterthought.
  - 1–4 Chinese characters (or 1–2 English words): monumental single-line centerpiece.
  - 5–10 Chinese characters: balanced 2-line hierarchy with generous kerning and zero occlusion.
  - If no subtitle is supplied, **never** invent extra text.

### 2. Grounding, Camera & Safe Zones
- Always establish a clear supporting plane (architectural floor, tabletop, plinth, horizon, or grid baseline).
- Match camera angle to style: straight-on frontal symmetry for engraving/editorial/minimalist covers; elevated 45° for clean 3D dioramas; subtle low-angle for epic scale.
- Enforce platform safe zones from [platform-catalog.md](./references/platform-catalog.md) (especially WeChat `2.35:1` center `1:1` safe zone and X `5:2` `1983×793` wide band).

### 3. AI Product & Minimal Brand Mark Rules (For AI Tool / Tech Articles)
When the article's core subject is a specific AI tool, model, or tech product:
- **Editorial Lightness First**: Prefer lightweight **2D flat graphic minimalism, continuous ink-line metaphors, or a single clean lightly-dimensional anchor** (#19, #20, #11, #14) with generous negative space. **NEVER** over-render a lightweight editorial concept into a heavy, glossy photorealistic hardware commercial.
- **Logo Fidelity & Anti-Fabrication**: If the user supplies an official logo image, preserve its exact silhouette and primary brand hue. Never distort a supplied logo into an unfamiliar symbol, and never fabricate fake trademark wordmarks that were not provided.
- **Strict Element Discipline**: Single-tool cover → strictly **1** anchor; dual-tool workflow cover (#20) → strictly **2** icons + **1** clean connecting line + **1** minimal midpoint node (never complex flowcharts or dashboards).

### 4. Color & Lighting Branching (Zero Conflict)
- **Monochrome / Engraving / Scratchboard (#1–5, #11, #13)**: Strict black, charcoal, and warm off-white paper (optional single spot accent in #3); rely on negative space and chiaroscuro.
- **Warm Still-Life (#6)**: Warm sand/beige surface, crisp raking sunlight shadows, muted matte objects.
- **Dark Tech & Artifacts (#14–15)**: Deep matte charcoal/black base with 1px luminous borders or macro tabletop lighting.
- **Light Tech & Minimal Connection (#19–20)**: Pure white / warm white / ultra-light gray canvas with vast negative space; keep any color or soft gradient strictly confined inside the anchor/connector, zero background glow spill.
- **Colorful Editorial / Clean 3D (#7–10, #12, #16–18, #21–24)**: Strictly 3–4 restrained, harmonious colors. No gaudy rainbow clutter.

### 5. Final Quality Gate
Before delivering:
1. Zero garbled characters, zero unrequested subtitles, zero fake serial numbers, signatures, or watermarks.
2. Safe zone preserved for the target platform crop.
3. Instant visual punch at first glance, clear metaphor at second glance, restrained craft at third glance.

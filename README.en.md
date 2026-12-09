# ai_goge

[中文](./README.md)

A focused AI Agent Skill (`editorial-cover`) for **restrained, high-taste international long-form article covers**.

Designed for writers on X Articles (`5:2`, `1983×793`), Substack, WeChat Official Accounts (`2.35:1`), Xiaohongshu (`3:4`, `1242×1660`), and independent newsletters — ditching flashy AI clichés in favor of quiet, editorial visual metaphors across **24 curated visual styles** (each with clear element limits and anti-over-rendering guardrails) and **233 deduplicated, craft-aligned international reference samples**.

![ai_goge 4-Style Contrast Hero Banner](./screenshots/hero-banner.jpg)

---

## Quick Install

Send this line to any AI Agent that supports Agent Skills:

```text
Please install the Skill from this repository: https://github.com/Daniel-Sunhelong/ai_goge
```

Or install via CLI:

```bash
npx skills add Daniel-Sunhelong/ai_goge
```

---

## Highlights

- **Pure Conceptual Cover Aesthetic**: Built for X Articles (`5:2`, `1983×793`, **wordless by default**), WeChat Official Accounts (`2.35:1`, **center `1:1` safe zone**), and Xiaohongshu (`3:4`, `1242×1660`, crisp short title).
- **Headline × Cover Packaging (6 Universal Rules)**: Proposes 3 high-CTR titles for untitled drafts or on request—concrete facts, 1-second clarity, curiosity gap, zero hype/buzzwords, and strict headline-cover complementarity.
- **3-Stage Master Art-Direction Protocol**: Visual Punch → Story Appeal Hook → Ruthless Subtraction + Anti-Cliché Blacklist (bans glowing blue brains, lightbulbs, flying cash, plain red arrows).
- **24-Bucket Rebuilt Reference Gallery**: Upgraded from the legacy 11 folders to **233 curated, deduplicated covers mapped 1-to-1 to all 24 official styles** (excluding talking-head portraits, social screenshots, and template clones). See [`skills/editorial-cover/references/reference-library.md`](./skills/editorial-cover/references/reference-library.md).

---

## Supported Platforms & Cover Ratios

See full safe-zone specifications in [`skills/editorial-cover/references/platform-catalog.md`](./skills/editorial-cover/references/platform-catalog.md):

| Platform / Cover Type | Target Ratio | Recommended Export | Safe Zone & Text Strategy |
| :--- | :---: | :---: | :--- |
| **X Articles Top Cover** | `5:2` | `1983 × 793` / `1500 × 600` | **Wordless by default**; keep focal subject within horizontal 15%–85% for mobile `2:1` feed crop |
| **WeChat Official Account Main Cover** | `2.35:1` | `900 × 383` / `1800 × 766` | Keep title & core focal object strictly inside the **center `1:1` square** for WeChat share crops |
| **X Profile Header Banner** | `3:1` | `1500 × 500` | Leave lower-left clear for profile avatar |
| **YouTube / Bilibili / X Post Image** | `16:9` | `1920 × 1080` / `1280 × 720` | Clean margins; avoid bottom-right timestamp overlay |
| **Substack / Editorial Newsletter** | `3:2` / `16:9` | `1456 × 970` / `1456 × 819` | Balanced editorial margins |
| **Xiaohongshu Vertical Cover** | `3:4` | `1242 × 1660` / `1080 × 1440` | **Bold short title by default** (≤ 2 lines); keep title & subject inside the **vertically centered `1:1` safe zone** (12%–15% top/bottom margin) |
| **Vertical Conceptual Poster** | `4:5` | `1080 × 1350` | Vertical focal hierarchy |
| **Podcast / WeChat Secondary Cover** | `1:1` | `1080 × 1080` | Centered symmetrical focal composition |

---

## Visual Style Showcase (16 Featured High-Contrast Works)

*(16 standout high-contrast picks below; all **233** categorized reference covers live inside [`skills/editorial-cover/references/style-gallery/`](./skills/editorial-cover/references/style-gallery/) **strictly for visual style study & calibration**.)*

| Style Direction | Reference Sample | Style Direction | Reference Sample |
| :---: | :---: | :---: | :---: |
| **01. Monochrome Engraving Scene** | ![01](./skills/editorial-cover/references/style-gallery/01-%E9%BB%91%E7%99%BD%E5%93%B2%E5%AD%A6%E7%89%88%E7%94%BB%E5%9C%BA%E6%99%AF%E9%A3%8E/%5B5-2%5D_%40ItsKieranDrew_2120866253367914557.jpg) | **02. Dark Scratchboard & Surrealism** | ![02](./skills/editorial-cover/references/style-gallery/02-%E6%9A%97%E9%BB%91%E5%88%AE%E7%89%88%E7%94%BB%E4%B8%8E%E9%BB%91%E7%99%BD%E8%B6%85%E7%8E%B0%E5%AE%9E%E5%8F%B2%E8%AF%97%E5%A4%A7%E7%89%87/%5B5-2%5D_%E5%BE%AE%E5%B0%8F%E5%AE%87%E8%88%AA%E5%91%98%E7%9A%84%E6%B4%9E%E7%AA%9F%E5%9B%9E%E8%B7%AF.jpg) |
| **03. Centered Engraving + Spot Accent** | ![03](./skills/editorial-cover/references/style-gallery/03-%E6%B5%85%E7%BA%B8%E5%BA%95%E5%B1%85%E4%B8%AD%E5%8D%95%E4%B8%80%E7%89%88%E7%94%BB%E6%84%8F%E8%B1%A1%2B%E5%8D%95%E7%82%B9%E8%89%B2/%5B16-9%E6%A8%AA%E7%89%88%5D_koe-3decisions.jpg) | **04. Dark Minimalist Geometry** | ![04](./skills/editorial-cover/references/style-gallery/04-%E9%BB%91%E5%BA%95%E6%9E%81%E7%AE%80%E5%87%A0%E4%BD%95%E5%93%B2%E7%90%86%E9%A3%8E/%5B5-2%5D_%40danshipper_2125635204018540754.jpg) |
| **06. Warm Sand-Beige Still-Life** | ![06](./skills/editorial-cover/references/style-gallery/06-%E6%9A%96%E7%B1%B3%E8%89%B2%E6%9E%81%E7%AE%80%E9%9D%99%E7%89%A9%E5%85%89%E5%BD%B1%E5%AE%9E%E6%8B%8D%E9%A3%8E/%5B5-2%5D_%40dickiebush_2102753461796262232.jpg) | **07. Classic Sculpture + Vivid Accent** | ![07](./skills/editorial-cover/references/style-gallery/07-%E5%8F%A4%E5%85%B8%E7%89%88%E7%94%BB%E9%9B%95%E5%83%8F%C3%97%E7%8E%B0%E4%BB%A3%E7%A7%91%E6%8A%80%E6%92%9E%E8%89%B2%E9%A3%8E/%5B16-9%E6%A8%AA%E7%89%88%5D_24-every-cover2.jpg) |
| **08. Editorial Photo Collage** | ![08](./skills/editorial-cover/references/style-gallery/08-%E7%BA%B8%E8%B4%A8%E6%9D%82%E5%BF%97%E6%8B%BC%E8%B4%B4%E9%A3%8E/%5B16-9%E6%A8%AA%E7%89%88%5D_06-every-midjourney.jpg) | **10. Risograph & Screenprint** | ![10](./skills/editorial-cover/references/style-gallery/10-%E5%AD%94%E7%89%88%E5%A5%97%E5%8D%B0%E4%B8%8E%E4%B8%9D%E7%BD%91%E5%8D%B0%E5%88%B7%E9%A3%8E/%5B5-2%5D_%40Nicolascole77_2084981623339489255.jpg) |
| **12. Mental Model & Diagram** | ![12](./skills/editorial-cover/references/style-gallery/12-%E6%9E%81%E7%AE%80%E6%80%9D%E7%BB%B4%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%A6%82%E5%BF%B5%E5%9B%BE%E8%A1%A8%E9%A3%8E/%5B16-9%E6%A8%AA%E7%89%88%5D_koe-human30.jpg) | **14. Dark Mode Bento Glow** | ![14](./skills/editorial-cover/references/style-gallery/14-%E6%9A%97%E9%BB%91%E6%9E%81%E7%AE%80%E5%8D%A1%E7%89%87%E5%85%89%E6%99%95%E7%A7%91%E6%8A%80%E9%A3%8E/%5B5-2%5D_%40rauchg_2127907745345229302.jpg) |
| **15. Dark Tactile Dossier Tabletop** | ![15](./skills/editorial-cover/references/style-gallery/15-%E6%9A%97%E9%BB%91%E5%AE%9E%E4%BD%93%E6%A1%A3%E6%A1%88%E4%B8%8E%E5%A4%8D%E5%8F%A4%E9%81%93%E5%85%B7%E6%A1%8C%E6%8B%8D%E9%A3%8E/%5B16-9%E6%A8%AA%E7%89%88%5D_dickie-ai.jpg) | **16. Map & Evidence Board** | ![16](./skills/editorial-cover/references/style-gallery/16-%E5%9C%B0%E5%9B%BE%E6%A1%A3%E6%A1%88%E4%B8%8E%E8%B0%83%E6%9F%A5%E6%8B%BC%E8%B4%B4%E6%9D%BF%E9%A3%8E/%5B5-2%5D_%40garrytan_2054064931515855118.jpg) |
| **18. Mid-Century Modern Poster** | ![18](./skills/editorial-cover/references/style-gallery/18-%E5%A4%8D%E5%8F%A4%E4%B8%AD%E4%B8%96%E7%BA%AA%E7%8E%B0%E4%BB%A3%E6%B5%B7%E6%8A%A5%E9%A3%8E/%5B3-2%E4%B8%93%E6%A0%8F%E6%A8%AA%E7%89%88%5D_079_Works_in_Progress_How_the_world_wiped_out_smallpox_for_under_two_bil.jpg) | **20. Dual-Brand Minimal Connection** | ![20](./skills/editorial-cover/references/style-gallery/20-%E5%8F%8C%E5%93%81%E7%89%8C%E6%9E%81%E7%AE%80%E5%8D%8F%E5%90%8C%E8%BF%9E%E6%8E%A5%E9%A3%8E/%5B5-2%5D_%40nutlope_2067281915887943890.jpg) |
| **21. Clean Studio 3D Diorama** | ![21](./skills/editorial-cover/references/style-gallery/21-%E6%9E%81%E7%AE%80%E5%BD%B1%E6%A3%9A3D%E5%89%A7%E5%9C%BA%E9%A3%8E/%5B3-2%E4%B8%93%E6%A0%8F%E6%A8%AA%E7%89%88%5D_095_The_Product_Compass_Claude_Agents_in_Your_Product_The_Ultimate_Guide_f.jpg) | **24. Surreal 35mm Conceptual Film** | ![24](./skills/editorial-cover/references/style-gallery/24-%E8%B6%85%E7%8E%B0%E5%AE%9E35mm%E7%94%B5%E5%BD%B1%E8%83%B6%E7%89%87%E6%A6%82%E5%BF%B5%E9%A3%8E/%5B5-2%5D_%40DavidOndrej1_2097685690662158387.jpg) |

---

## Complete Guide to All 24 Curated Visual Styles

Full craft rules and guardrails live in [`skills/editorial-cover/references/styles-catalog.md`](./skills/editorial-cover/references/styles-catalog.md). By default, the skill recommends **4 contrasting styles** for each article, or you can request any style `#1–24` directly:

### A. Philosophical Engraving & Monochrome Depth (5 Styles)

1. **Monochrome Philosophical Engraving Scene** ([5 samples](./skills/editorial-cover/references/style-gallery/01-%E9%BB%91%E7%99%BD%E5%93%B2%E5%AD%A6%E7%89%88%E7%94%BB%E5%9C%BA%E6%99%AF%E9%A3%8E))
   - **Craft**: 19th-century copperplate cross-hatching and pen stippling on warm aged off-white paper; 1–2 tiny solitary silhouettes facing monumental symbolic architecture.
   - **Guardrail**: Keep lines crisp and quiet; zero color, zero cluttered background details.
   - **Best for**: Philosophy essays, cognitive frameworks, long-form personal reflections.
2. **Dark Chiaroscuro Scratchboard & Ink Surrealism** ([18 samples](./skills/editorial-cover/references/style-gallery/02-%E6%9A%97%E9%BB%91%E5%88%AE%E7%89%88%E7%94%BB%E4%B8%8E%E9%BB%91%E7%99%BD%E8%B6%85%E7%8E%B0%E5%AE%9E%E5%8F%B2%E8%AF%97%E5%A4%A7%E7%89%87))
   - **Craft**: Pitch-black void with razor-fine white-on-black scratchboard lines, stippling, and dramatic light shafts (subterranean caverns, lone chess king, circular library).
   - **Guardrail**: Preserve true-black negative space; never flatten into muddy mid-gray; best wordless.
   - **Best for**: Deep-work manifestos, existential tech essays, `5:2` X Article headers.
3. **Centered Isolated Engraving Object + Spot Accent** ([9 samples](./skills/editorial-cover/references/style-gallery/03-%E6%B5%85%E7%BA%B8%E5%BA%95%E5%B1%85%E4%B8%AD%E5%8D%95%E4%B8%80%E7%89%88%E7%94%BB%E6%84%8F%E8%B1%A1%2B%E5%8D%95%E7%82%B9%E8%89%B2))
   - **Craft**: Vast empty pale-gray or cream paper with **one single** classical ink-engraving object centered cleanly, optionally accented by 1 vivid red or blue spot element.
   - **Guardrail**: Strictly 1 central object; never add extra floating props, borders, or landscapes.
   - **Best for**: Binary choices, discipline, mental models, quiet opinion pieces.
4. **Dark Minimalist Geometry** ([6 samples](./skills/editorial-cover/references/style-gallery/04-%E9%BB%91%E5%BA%95%E6%9E%81%E7%AE%80%E5%87%A0%E4%BD%95%E5%93%B2%E7%90%86%E9%A3%8E))
   - **Craft**: Pure matte black canvas with sharp white geometric lines, orbital curves, or ultra-clean distilled typography.
   - **Guardrail**: Zero gradients, zero 3D bevels, zero decorative noise.
   - **Best for**: Strategy memos, engineering philosophy, contrarian takes.
5. **Blackout Poetry & Ink-Redacted Book Page** ([2 samples](./skills/editorial-cover/references/style-gallery/05-%E6%B6%82%E9%BB%91%E8%AF%97%E4%B8%8E%E9%BB%91%E5%A2%A8%E5%88%A0%E5%87%8F%E4%B9%A6%E9%A1%B5%E9%A3%8E))
   - **Craft**: Vintage printed book page heavily redacted with bold brushed black ink, leaving only 3–8 crisp white words exposed.
   - **Guardrail**: Keep exposed words razor-legible and true to paper book print texture.
   - **Best for**: Book reviews, industry demystification, punchy vertical Xiaohongshu covers.

### B. Minimalist Still-Life, Editorial Print & Diagrams (8 Styles)

6. **Warm Sand-Beige Minimalist Still-Life Photography** ([14 samples](./skills/editorial-cover/references/style-gallery/06-%E6%9A%96%E7%B1%B3%E8%89%B2%E6%9E%81%E7%AE%80%E9%9D%99%E7%89%A9%E5%85%89%E5%BD%B1%E5%AE%9E%E6%8B%8D%E9%A3%8E))
   - **Craft**: Tactile sand-beige surface, crisp raking afternoon sunlight casting architectural shadows, and 1–2 real objects forming a quiet metaphor (sketch vs. bronze bull, stacked notebooks).
   - **Guardrail**: Maximum 2 physical objects; natural quiet sunlight, never glossy commercial ad lighting.
   - **Best for**: Writing craft, craftsmanship, long-term compounding, founder reflections.
7. **Classic Engraving/Sculpture + Vivid Modern Accent** ([13 samples](./skills/editorial-cover/references/style-gallery/07-%E5%8F%A4%E5%85%B8%E7%89%88%E7%94%BB%E9%9B%95%E5%83%8F%C3%97%E7%8E%B0%E4%BB%A3%E7%A7%91%E6%8A%80%E6%92%9E%E8%89%B2%E9%A3%8E))
   - **Craft**: Classical marble bust or antique engraving collided with 1 vivid modern solid color (electric yellow, cobalt blue, vermilion) and modern tech objects.
   - **Guardrail**: Limit vivid accent to 1 solid color; avoid multi-color rainbow clutter.
   - **Best for**: AI vs. humanities, technology ethics, timeless ideas meeting modern software.
8. **Editorial Photo Collage** ([11 samples](./skills/editorial-cover/references/style-gallery/08-%E7%BA%B8%E8%B4%A8%E6%9D%82%E5%BF%97%E6%8B%BC%E8%B4%B4%E9%A3%8E))
   - **Craft**: Cutout vintage photographs or engravings layered with restrained flat geometric shapes and crisp torn-paper edges.
   - **Guardrail**: Keep cutout count ≤ 4; preserve generous clean paper breathing room.
   - **Best for**: Cultural commentary, lifestyle essays, interdisciplinary features.
9. **Minimalist Grid Typographic** ([11 samples](./skills/editorial-cover/references/style-gallery/09-%E7%BD%91%E6%A0%BC%E6%9E%81%E7%AE%80%E5%A4%A7%E5%AD%97%E6%8A%A5%E9%A3%8E))
   - **Craft**: Disciplined Swiss modular grid where oversized bold sans-serif or refined serif type acts as architecture over high-contrast blocks or clean white space.
   - **Guardrail**: Zero gradient text, zero drop-shadow gimmicks, zero fake filler micro-text.
   - **Best for**: Manifestos, annual roundups, Substack columns, high-CTR Xiaohongshu covers.
10. **Risograph & Fine Screenprint** ([12 samples](./skills/editorial-cover/references/style-gallery/10-%E5%AD%94%E7%89%88%E5%A5%97%E5%8D%B0%E4%B8%8E%E4%B8%9D%E7%BD%91%E5%8D%B0%E5%88%B7%E9%A3%8E))
    - **Craft**: 2–3 muted ink-layer slight misregistration, organic paper tooth, halftone grain, independent print finish.
    - **Guardrail**: Maximum 3 ink colors; keep flat graphic print feel.
    - **Best for**: Playbooks, creative workflows, creator essays, podcast art.
11. **Minimalist Editorial Line Art** ([14 samples](./skills/editorial-cover/references/style-gallery/11-%E6%9E%81%E7%AE%80%E9%BB%91%E7%99%BD%E7%BA%BF%E6%9D%A1%E6%8F%92%E7%94%BB%E9%A3%8E))
    - **Craft**: Clean expressive ink linework on warm off-white paper with a witty conceptual metaphor and minimal single-color accent.
    - **Guardrail**: Keep 2D flat lightness; NEVER over-render into photorealistic 3D objects.
    - **Best for**: Workplace dynamics, product management, organizational culture, witty essays.
12. **Minimalist Mental Model & Conceptual Diagram** ([22 samples](./skills/editorial-cover/references/style-gallery/12-%E6%9E%81%E7%AE%80%E6%80%9D%E7%BB%B4%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%A6%82%E5%BF%B5%E5%9B%BE%E8%A1%A8%E9%A3%8E))
    - **Craft**: Ultra-clean white or dark canvas featuring **one single** memorable conceptual diagram (2×2 matrix, compounding curve, concentric grid, agent loop) with crisp minimal labels.
    - **Guardrail**: Maximum 1 diagram; zero dashboard clutter or unreadable tiny text.
    - **Best for**: Business breakdowns, technical architecture, growth curves, AI workflow explainers.
13. **Vintage Newspaper & Historical Archival Print** ([3 samples](./skills/editorial-cover/references/style-gallery/13-%E5%A4%8D%E5%8F%A4%E6%97%A7%E6%8A%A5%E7%BA%B8%E4%B8%8E%E5%8E%86%E5%8F%B2%E6%A1%A3%E6%A1%88%E4%B9%A6%E5%88%8A%E9%A3%8E))
    - **Craft**: Aged newsprint tone, classic masthead hierarchy, archival monochrome photography and halftone print grain.
    - **Guardrail**: Authentic archival restraint; avoid fake random gibberish body paragraphs.
    - **Best for**: Industry history, macroeconomics, classic case studies, biographies.

### C. Tech, Minimal AI Brand & Documentary (7 Styles)

14. **Dark Mode Bento Glow** ([17 samples](./skills/editorial-cover/references/style-gallery/14-%E6%9A%97%E9%BB%91%E6%9E%81%E7%AE%80%E5%8D%A1%E7%89%87%E5%85%89%E6%99%95%E7%A7%91%E6%8A%80%E9%A3%8E))
    - **Craft**: Deep charcoal-black canvas, 1px subtle glowing borders, soft radial ambient glow, and crisp modern sans-serif typography.
    - **Guardrail**: Restrain glow to 1–2 subtle hues; zero cyberpunk neon overload or floating code rain.
    - **Best for**: AI model releases, developer infrastructure, engineering deep dives.
15. **Dark Tactile Artifact & Dossier Tabletop** ([6 samples](./skills/editorial-cover/references/style-gallery/15-%E6%9A%97%E9%BB%91%E5%AE%9E%E4%BD%93%E6%A1%A3%E6%A1%88%E4%B8%8E%E5%A4%8D%E5%8F%A4%E9%81%93%E5%85%B7%E6%A1%8C%E6%8B%8D%E9%A3%8E))
    - **Craft**: Matte black studio tabletop macro photography of tangible physical objects (wax-sealed classified dossier, fanned retro cassettes) with type printed naturally on the object.
    - **Guardrail**: Keep background pure dark matte; zero messy desk clutter.
    - **Best for**: Field playbooks, postmortems, curated toolkits, premium newsletters.
16. **Documentary Map & Evidence Board** ([3 samples](./skills/editorial-cover/references/style-gallery/16-%E5%9C%B0%E5%9B%BE%E6%A1%A3%E6%A1%88%E4%B8%8E%E8%B0%83%E6%9F%A5%E6%8B%BC%E8%B4%B4%E6%9D%BF%E9%A3%8E))
    - **Craft**: Aged kraft paper, topographic/historical maps, pinned evidence walls, connecting threads, and angled documentary depth.
    - **Guardrail**: Keep visual focal path clear so the board feels structured, not chaotic.
    - **Best for**: Investigative journalism, supply-chain teardowns, geopolitics, historical narratives.
17. **Flat Geometric Vector Gradient** ([5 samples](./skills/editorial-cover/references/style-gallery/17-%E6%89%81%E5%B9%B3%E7%9F%A2%E9%87%8F%E6%B8%90%E5%8F%98%E7%A7%91%E6%99%AE%E9%A3%8E))
    - **Craft**: Crisp flat geometric vector shapes paired with smooth luminous gradients conveying cosmic or algorithmic order.
    - **Guardrail**: Sharp vector edges; zero messy photorealistic textures.
    - **Best for**: Science explainers, algorithmic concepts, future trend outlooks.
18. **Mid-Century Modern Retro Poster** ([18 samples](./skills/editorial-cover/references/style-gallery/18-%E5%A4%8D%E5%8F%A4%E4%B8%AD%E4%B8%96%E7%BA%AA%E7%8E%B0%E4%BB%A3%E6%B5%B7%E6%8A%A5%E9%A3%8E))
    - **Craft**: 1950s–1970s golden-age editorial magazine illustration, stylized geometric storytelling, warm muted retro palette, subtle paper grain.
    - **Guardrail**: Strictly 3–4 muted retro colors; clean flat geometric forms.
    - **Best for**: Tech-humanities features, narrative journalism, historical progress stories.
19. **Minimal Light Tech & Single Anchor** ([10 samples](./skills/editorial-cover/references/style-gallery/19-%E6%B5%85%E7%99%BD%E6%9E%81%E7%AE%80%E8%BD%BB%E7%A7%91%E6%8A%80%E4%B8%8E%E5%8D%95%E9%94%9A%E7%82%B9%E9%A3%8E))
    - **Craft**: Pure white, warm white, or ultra-light cool-gray canvas with vast negative space and **one single** visual anchor (clean product mark, continuous ink line, or minimal UI pill).
    - **Guardrail**: Confine all color inside the single anchor; NEVER add background grids, code, glow spill, or heavy hardware-ad gloss.
    - **Best for**: Single AI tool tutorials, open-source releases, clean engineering changelogs.
20. **Dual-Brand Minimal Connection** ([6 samples](./skills/editorial-cover/references/style-gallery/20-%E5%8F%8C%E5%93%81%E7%89%8C%E6%9E%81%E7%AE%80%E5%8D%8F%E5%90%8C%E8%BF%9E%E6%8E%A5%E9%A3%8E))
    - **Craft**: Light minimalist canvas with vast breathing room; two equal-sized clean tool icons (left & right) joined by **one** clean connector or `vs` / `+` focal node.
    - **Guardrail**: Express exactly **one** relationship between 2 tools; NEVER draw multi-branch architecture diagrams or dashboards.
    - **Best for**: Tool-integration guides (e.g., Claude + MCP / TradingView), head-to-head model comparisons.

### D. Clean Cinematic & Sculpted 3D (4 Styles)

21. **Clean Studio 3D Diorama** ([10 samples](./skills/editorial-cover/references/style-gallery/21-%E6%9E%81%E7%AE%80%E5%BD%B1%E6%A3%9A3D%E5%89%A7%E5%9C%BA%E9%A3%8E))
    - **Craft**: Low-saturation minimalist studio stage, plinths, and clean geometric props (glass prism refraction, mossy retro monitor, wooden block) under softbox lighting.
    - **Guardrail**: Keep prop count minimal and palette ≤ 3–4 colors; zero cheap plastic glare.
    - **Best for**: Product launches, AI agent design philosophy, systems essays.
22. **Clean Brick-Built Miniature** ([1 sample](./skills/editorial-cover/references/style-gallery/22-%E7%A7%AF%E6%9C%A8%E6%8B%BC%E6%90%AD%E5%BE%AE%E7%BC%A9%E9%A3%8E))
    - **Craft**: Restrained 3–4 color modular blocks, dominoes, or matte ABS bricks arranged in crisp studio macro framing.
    - **Guardrail**: Avoid chaotic rainbow brick piles; maintain architectural composition.
    - **Best for**: Modular architecture, chain reactions, building-from-scratch tutorials.
23. **Minimalist Paper Cut & Origami** ([2 samples](./skills/editorial-cover/references/style-gallery/23-%E7%AB%8B%E4%BD%93%E7%BA%B8%E8%89%BA%E5%BE%AE%E7%BC%A9%E9%9B%95%E5%A1%91%E9%A3%8E))
    - **Craft**: Multi-layered heavyweight art cardstock, crisp folded origami facets, and soft layered drop shadows.
    - **Guardrail**: Keep layer palette muted and cohesive (2–4 tones).
    - **Best for**: Knowledge factories, information workflows, editorial systems.
24. **Surreal 35mm Conceptual Photography** ([15 samples](./skills/editorial-cover/references/style-gallery/24-%E8%B6%85%E7%8E%B0%E5%AE%9E35mm%E7%94%B5%E5%BD%B1%E8%83%B6%E7%89%87%E6%A6%82%E5%BF%B5%E9%A3%8E))
    - **Craft**: Authentic 35mm film grain, calm symmetrical cinematic lighting, and dramatic crowd or scale contrast (one vivid figure against muted gray silhouettes, monumental light gaps).
    - **Guardrail**: Calm cinematic framing; zero artificial HDR look and **no talking-head portraits**.
    - **Best for**: Macro predictions, contrarian essays, year-end retrospective long-reads.

---

## Real-World Demo: Article → 3-Stage Ideation → Dual-Style Covers

Below is an actual end-to-end run on a long-form engineering essay (*Critical Thinking When Agents Do the Work*):

1. **Core Paradox Extraction**: Skipping cliché robots and glowing brains, the Visual Creativity Engine distills the central tension—agents generate fluent work and green checks in seconds, yet human accountability cannot be offloaded.
2. **Concept & Subtraction**: Distilled into **The Hollow Signature**—a pristine top-side stamp or plinth whose supporting foundation is quietly crumbling underneath.
3. **Final Exports (X Articles `5:2`, `1983×793`, wordless)**: Generated across two contrasting styles from the same concept:

| Selected Style | Generated Top Cover (`1983 × 793`, wordless) |
| :--- | :---: |
| **#03 Centered Isolated Engraving + Spot Accent**<br>One tilted wooden seal fracturing into stippled ink dust on vast pale archival paper, punctuated by a single crimson ink droplet | ![Style 03 Demo](./screenshots/demo-critical-thinking-style03.jpg) |
| **#07 Classic Engraving + Vivid Modern Accent**<br>Flat electric-teal backdrop: a classical scribe poised over a hollowed, crumbling stone plinth facing stacked manuscripts and a bright green checkmark | ![Style 07 Demo](./screenshots/demo-critical-thinking-style07.jpg) |

---

> [!NOTE]
> **Reference-Only Disclaimer**: The 233 curated images inside `style-gallery/` are included **strictly for visual style study and AI art-direction reference**. Never copy original compositions or redistribute them commercially. All copyrights belong to their respective original creators; open an issue for immediate removal upon request.

## License

Skill instructions and code in this repository are released under the [MIT License](./LICENSE).

> Want a dedicated **3D Personal IP** for consistent inline article illustrations? Check out the standalone companion repo: [`ai_goge_ip`](https://github.com/Daniel-Sunhelong/ai_goge_ip)

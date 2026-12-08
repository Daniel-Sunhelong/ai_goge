# ai_goge

[中文](./README.md)

A focused AI Agent Skill (`editorial-cover`) for **restrained, high-taste international long-form article covers**.

Designed for writers on X Articles (`5:2`, `1983×793`), Substack, WeChat Official Accounts (`2.35:1`), Xiaohongshu (`3:4`, `1242×1660`), and independent newsletters — ditching flashy AI clichés in favor of quiet, editorial visual metaphors across **24 curated visual styles** (each with clear element limits and anti-over-rendering guardrails) and **134 organized international style reference samples**.

![ai_goge 4-Style Contrast Hero Banner](./screenshots/hero-banner.jpg)

---

## Quick Install

Send this line to any AI Agent that supports Agent Skills:

```text
Please install the Skill from this repository: https://github.com/Daniel-Sunhelong/ai_goge
```

---

## Highlights

- **Pure Conceptual Cover Aesthetic**: Built for X Articles (`5:2`, `1983×793`, **wordless by default**), WeChat Official Accounts (`2.35:1`, **center `1:1` safe zone**), and Xiaohongshu (`3:4`, `1242×1660`, crisp short title).
- **Headline × Cover Packaging (6 Universal Rules)**: Proposes 3 high-CTR titles for untitled drafts or on request—concrete facts, 1-second clarity, curiosity gap, zero hype/buzzwords, and strict headline-cover complementarity.
- **3-Stage Master Art-Direction Protocol**: Visual Punch → Story Appeal Hook → Ruthless Subtraction + Anti-Cliché Blacklist (bans glowing blue brains, lightbulbs, flying cash, plain red arrows).
- **24 Equal Curated International Styles**: Recommends 4 contrasting styles by default (or lets users browse all 24 / pick any `#1–24`). See [`skills/editorial-cover/references/styles-catalog.md`](./skills/editorial-cover/references/styles-catalog.md).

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

## Visual Style Showcase (10 Featured High-Contrast Samples)

*(10 featured previews below; all **134** categorized reference samples are kept in [`skills/editorial-cover/references/style-gallery/`](./skills/editorial-cover/references/style-gallery/) **strictly for visual style study & calibration**.)*

| Style Direction | Reference Sample | Style Direction | Reference Sample |
| :---: | :---: | :---: | :---: |
| **01. Dark Scratchboard & Ink Surrealism** | ![01](./skills/editorial-cover/references/style-gallery/01-%E6%9A%97%E9%BB%91%E5%88%AE%E7%89%88%E7%94%BB%E4%B8%8E%E9%BB%91%E7%99%BD%E8%B6%85%E7%8E%B0%E5%AE%9E%E5%A4%A7%E7%89%87/%5B5-2%5D_%E5%BE%AE%E5%B0%8F%E5%AE%87%E8%88%AA%E5%91%98%E7%9A%84%E6%B4%9E%E7%AA%9F%E5%9B%9E%E8%B7%AF.jpg) | **02. Centered Engraving + Spot Accent** | ![02](./skills/editorial-cover/references/style-gallery/02-%E6%B5%85%E7%BA%B8%E5%BA%95%E5%B1%85%E4%B8%AD%E5%8D%95%E4%B8%80%E5%8F%A4%E5%85%B8%E7%89%88%E7%94%BB/%5B16-9%E6%A8%AA%E7%89%88%5D_koe-3decisions.jpg) |
| **03. Warm Sand-Beige Still-Life** | ![03](./skills/editorial-cover/references/style-gallery/03-%E6%9A%96%E7%B1%B3%E8%89%B2%E6%9E%81%E7%AE%80%E9%9D%99%E7%89%A9%E5%85%89%E5%BD%B1%E5%AE%9E%E6%8B%8D/%5B5-2%5D_HTy4iQsXYAERjB9.jpeg) | **04. Dark Tactile Artifact & Dossier** | ![04](./skills/editorial-cover/references/style-gallery/04-%E6%9A%97%E9%BB%91%E5%AE%9E%E4%BD%93%E6%A1%A3%E6%A1%88%E4%B8%8E%E8%B4%A8%E6%84%9F%E9%81%93%E5%85%B7/%5B16-9%E6%A8%AA%E7%89%88%5D_dickie-ai.jpg) |
| **05. Classic Sculpture + Vivid Accent** | ![05](./skills/editorial-cover/references/style-gallery/05-%E5%8F%A4%E5%85%B8%E8%89%BA%E6%9C%AF%E9%9B%95%E5%83%8F%E4%B8%8E%E7%8E%B0%E4%BB%A3%E6%8B%BC%E8%B4%B4/%5B16-9%E6%A8%AA%E7%89%88%5D_24-every-cover2.jpg) | **06. Mental Model & Dark Geometry** | ![06](./skills/editorial-cover/references/style-gallery/06-%E6%9E%81%E7%AE%80%E6%80%9D%E7%BB%B4%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%95%B0%E6%8D%AE%E5%9B%BE%E8%A1%A8/%5B16-9%E6%A8%AA%E7%89%88%5D_koe-niche.png) |
| **07. Minimalist Editorial Line Art** | ![07](./skills/editorial-cover/references/style-gallery/07-%E6%9E%81%E7%AE%80%E9%BB%91%E7%99%BD%E7%BA%BF%E7%A8%BF%E4%B8%8E%E8%BD%BB%E7%BC%96%E8%BE%91%E6%8F%92%E7%94%BB/%5B1-1%E6%96%B9%E5%9B%BE%5D_26-fs-mental-models.jpg) | **08. Painterly Narrative & Retro** | ![08](./skills/editorial-cover/references/style-gallery/08-%E8%89%BA%E6%9C%AF%E7%BB%98%E7%94%BB%E4%B8%8E%E5%8F%99%E4%BA%8B%E6%8F%92%E7%94%BB/%5B3-2%E4%B8%93%E6%A0%8F%E6%A8%AA%E7%89%88%5D_079_Works%20in%20Progress__How%20the%20world%20wiped%20out%20smallpox%20for%20under%20two%20bil.jpg) |
| **09. Blackout Poetry & Minimalist Grid** | ![09](./skills/editorial-cover/references/style-gallery/09-%E7%BD%91%E6%A0%BC%E6%9E%81%E7%AE%80%E5%A4%A7%E5%AD%97%E6%8A%A5%E4%B8%8E%E6%B6%82%E9%BB%91%E8%AF%97/%5B3-4%E7%AB%96%E7%89%88%5D_17-austin-blackout.jpeg) | **10. Surreal Cinematic & Documentary** | ![10](./skills/editorial-cover/references/style-gallery/10-%E7%94%B5%E5%BD%B1%E6%84%9F%E7%BA%AA%E5%AE%9E%E4%B8%8E%E5%8E%86%E5%8F%B2%E4%BA%BA%E7%89%A9%E6%91%84%E5%BD%B1/%5B16-9%E6%A8%AA%E7%89%88%5D_mack-weird.jpg) |

---

> [!NOTE]
> **Reference-Only Disclaimer**: The 134 curated images inside `style-gallery/` are included **strictly for visual style study and AI art-direction reference**. Never copy original compositions or redistribute them commercially. All copyrights belong to their respective original creators; open an issue for immediate removal upon request.

## License

Skill instructions and code in this repository are released under the [MIT License](./LICENSE).

> Want a dedicated **3D Personal IP** for consistent inline article illustrations? Check out the standalone companion repo: [`ai_goge_ip`](https://github.com/Daniel-Sunhelong/ai_goge_ip)

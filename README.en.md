# ai_goge

[中文](./README.md)

A focused AI Agent Skill (`editorial-cover`) for **restrained, high-taste international long-form article covers**.

Designed for writers on X Articles (`5:2`, `1983×793`), Substack, WeChat Official Accounts (`2.35:1`), and independent newsletters — ditching flashy AI clichés in favor of quiet, editorial visual metaphors across **22 curated visual styles** and **134 organized style reference examples**.

![Monochrome Philosophical Engraving 5:2 Sample](./screenshots/monochrome-philosophical-engraving-5x2.jpg)

---

## Quick Install

Send this line to any AI Agent that supports Agent Skills:

```text
Please install the Skill from this repository: https://github.com/Daniel-Sunhelong/ai_goge
```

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
| **Xiaohongshu / Vertical Poster** | `3:4` / `4:5` | `1242 × 1660` / `1080 × 1350` | Vertical focal hierarchy |
| **Podcast / WeChat Secondary Cover** | `1:1` | `1080 × 1080` | Centered symmetrical focal composition |

---

## Highlights

- **Pure Conceptual Cover Aesthetic**: Defaults to **wordless** pure-metaphor artwork for X Articles (`5:2`, `1983×793`) and enforces a **center `1:1` share-crop safe zone** for WeChat Official Accounts (`2.35:1`).
- **Visual Creativity Engine + Anti-Cliché Blacklist**: Bans generic AI tropes (glowing blue brains, lightbulbs, flying cash, plain red arrows) and pitches 2–3 fresh art-direction concepts straight from your article.
- **22 Curated International Styles**: See [`skills/editorial-cover/references/styles-catalog.md`](./skills/editorial-cover/references/styles-catalog.md).
- **134-Image Style Reference Gallery**: Organized into 11 clean style folders tagged with aspect ratios in [`skills/editorial-cover/references/style-gallery/`](./skills/editorial-cover/references/style-gallery/) (see [`reference-library.md`](./skills/editorial-cover/references/reference-library.md)).

> [!NOTE]
> **Reference-Only Disclaimer**: Images inside `style-gallery/` are included **strictly for visual style study and AI art-direction reference**. Never copy original compositions or redistribute them commercially. All copyrights belong to their respective original creators; open an issue for immediate removal upon request.

---

## License

Skill instructions and code in this repository are released under the [MIT License](./LICENSE).

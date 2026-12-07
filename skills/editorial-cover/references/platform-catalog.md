# Platform Aspect Ratios & Safe Zones

| Platform / Use Case | Target Ratio | Recommended Export Size | Closest Native Gen Ratio (if unsupported) | Safe Zone Rule |
| :--- | :--- | :--- | :--- | :--- |
| **X Articles Top Cover (X 长文顶图)** | `5:2` | `1983 × 793` or `1500 × 600` | `16:9` or `21:9` (frame inside center 5:2 horizontal band, then crop) | Keep primary subject within horizontal 15%–85% so mobile 2:1 feed preview never clips focal elements. Default **wordless**. |
| **WeChat Main Cover (公众号头条)** | `2.35:1` | `900 × 383` (or `1800 × 766`) | `16:9` or `21:9` (frame inside center band, then crop) | **CRITICAL**: Keep main title and primary focal object strictly inside the **center `1:1` square** so WeChat share cards (which auto-crop to `1:1`) never slice off text. |
| **X Profile Header (X 主页头图)** | `3:1` | `1500 × 500` | `21:9` or `16:9` | Keep lower-left corner clear for the profile avatar overlap. |
| **YouTube / Bilibili / X Post Image** | `16:9` | `1920 × 1080` or `1280 × 720` | `16:9` | Leave clean margins; keep text away from bottom-right duration badge. |
| **Substack / Editorial Newsletter** | `3:2` or `16:9` | `1456 × 970` or `1456 × 819` | `3:2` or `16:9` | Clean balanced margins; generous breathing room. |
| **Xiaohongshu Cover (小红书竖版封面)** | `3:4` | `1242 × 1660` or `1080 × 1440` | `3:4` | **Default WITH bold short title** (≤ 2 lines, legible in dual-column mobile feed). Keep title & focal subject inside the **vertically centered `1:1` safe zone** (leave top & bottom ~12%–15% clean breathing room to avoid feed crop & bottom UI overlap). |
| **Vertical Conceptual Poster (竖版海报)** | `4:5` | `1080 × 1350` | `4:5` | Vertical focal hierarchy; avoid edge crowding. |
| **Podcast / WeChat Secondary Cover** | `1:1` | `1080 × 1080` | `1:1` | Centered symmetrical focal composition. |

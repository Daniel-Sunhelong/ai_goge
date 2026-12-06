# ai_goge

[English](./README.en.md)

一套面向 AI Agent 的**海外深度长文顶图封面（`editorial-cover`）**视觉创作 Skill。

拒绝花哨堆砌和廉价 AI 俗套，聚焦全球顶流长文创作者（X Articles、Substack、公众号深度长文）最耐看的 **22 种克制高级视觉风格**，内置 **5 大艺术总监级创意法则 + 去俗套黑名单**，以及 **134 张按风格与尺寸归类的海外封面参考图库**。

![Monochrome Philosophical Engraving 5:2 Sample](./screenshots/monochrome-philosophical-engraving-5x2.jpg)

---

## 一键安装

把下面这句话发给支持 Agent Skills 的 AI 工具即可安装：

```text
请安装这个仓库里的 Skill：https://github.com/Daniel-Sunhelong/ai_goge
```

---

## 核心特性

* **纯概念顶图美学**：专为 X Articles（`5:2`，`1983×793`，默认**纯图无字**）与微信公众号头条（`2.35:1`，内置**中心 `1:1` 转发防裁切安全区**）优化。
* **5 大视觉创意引擎 + 去俗套黑名单**：强制跳过“发光蓝大脑、头顶灯泡、漫天钞票、普通上升箭头”等烂大街符号，自动从文章里提炼核心矛盾、视觉置换、尺度反差或临界瞬间。
* **交互式智能提案**：直接丢一篇文章进来，自动给出 **2–3 个不俗套的创意方案 + 3–4 种最搭的海外风格 + 画幅选项**，一键点选即可出图。

---

## 支持的平台与封面尺寸

完整安全区与生图比例映射见 [`skills/editorial-cover/references/platform-catalog.md`](./skills/editorial-cover/references/platform-catalog.md)：

| 平台 / 场景 | 目标比例 | 推荐导出尺寸 | 安全区与排版策略 |
| :--- | :---: | :---: | :--- |
| **X Articles（X 长文顶图）** | `5:2` | `1983 × 793` / `1500 × 600` | 默认**纯图无字**；核心主体落在横向 15%–85%（防手机端 `2:1` 预览裁切） |
| **微信公众号头条封面** | `2.35:1` | `900 × 383` / `1800 × 766` | 主标题与核心视觉严格落在**正中央 `1:1` 安全区**（防转发好友/朋友圈裁字） |
| **X 个人主页背景头图** | `3:1` | `1500 × 500` | 左下角留空避开头像遮挡 |
| **YouTube / B站 / X 推文配图** | `16:9` | `1920 × 1080` / `1280 × 720` | 四周留呼吸感，避开右下角时长角标 |
| **Substack / 独立专栏封面** | `3:2` / `16:9` | `1456 × 970` / `1456 × 819` | 杂志出版级均衡留白 |
| **小红书封面 / 竖版概念海报** | `3:4` / `4:5` | `1242 × 1660` / `1080 × 1350` | 纵向主次层级构图 |
| **播客封面 / 公众号次条方图** | `1:1` | `1080 × 1080` | 中心对称聚焦构图 |

---

## 内置 22 种海外深度视觉风格

完整工艺规范见 [`skills/editorial-cover/references/styles-catalog.md`](./skills/editorial-cover/references/styles-catalog.md)：

* **A. 哲学版画与黑白深度（5 种 — 顶图无字绝杀）**
  1. 黑白哲学版画场景风 ｜ 2. 暗黑刮版画 / 黑白超现实史诗大片 ｜ 3. 浅纸底居中单一版画意象 + 单点色 ｜ 4. 黑底极简几何哲理风 ｜ 5. 涂黑诗 / 黑墨删减书页风
* **B. 极简静物、编辑印刷与思维图表（8 种）**
  6. 暖米色极简静物光影实拍风 ｜ 7. 古典版画雕像 × 现代科技撞色风 ｜ 8. 纸质杂志拼贴风 ｜ 9. 网格极简大字报风 ｜ 10. 孔版套印 / 丝网印刷风 ｜ 11. 极简黑白线条插画风 ｜ 12. 极简思维模型 / 概念图表风 ｜ 13. 复古旧报纸 / 历史档案书刊风
* **C. 暗黑科技、实体道具与纪实（5 种）**
  14. 暗黑极简卡片光晕科技风 ｜ 15. 暗黑实体档案 / 复古实物道具桌拍风 ｜ 16. 地图档案与调查拼贴板风 ｜ 17. 扁平矢量渐变科普风 ｜ 18. 复古中世纪现代海报风
* **D. 极简电影与干净 3D（4 种）**
  19. 极简影棚 3D 剧场风 ｜ 20. 积木拼搭微缩风 ｜ 21. 立体纸艺微缩雕塑风 ｜ 22. 超现实 35mm 电影胶片概念风

---

## 使用示例

### 1. 扔一篇文章，自动出创意 + 推风格做 X 长文顶图
```text
用 editorial-cover 帮我给这篇文章配一张 X 长文 5:2 顶图封面：
（粘贴文章内容或 Markdown 文件路径）
```

### 2. 指定风格与公众号 2.35:1 封面
```text
用 editorial-cover，选 #2 暗黑刮版画风格，帮我做一张 2.35:1 公众号头条封面，主题是《一人公司的系统杠杆》
```

---

## 风格参考样图墙（直接预览）

*(以下样图除首张原创外，均取自 `style-gallery/`，**仅作视觉风格学习与审美校准参考**；点击目录可查看全部 134 张分类参考图。)*

| 风格方向 | 参考样图 | 风格方向 | 参考样图 |
| :---: | :---: | :---: | :---: |
| **01. 暗黑刮版画与黑白超现实大片** | ![01](./skills/editorial-cover/references/style-gallery/01-%E6%9A%97%E9%BB%91%E5%88%AE%E7%89%88%E7%94%BB%E4%B8%8E%E9%BB%91%E7%99%BD%E8%B6%85%E7%8E%B0%E5%AE%9E%E5%A4%A7%E7%89%87/%5B5-2%5D_%E5%BE%AE%E5%B0%8F%E5%AE%87%E8%88%AA%E5%91%98%E7%9A%84%E6%B4%9E%E7%AA%9F%E5%9B%9E%E8%B7%AF.jpg) | **02. 浅纸底居中单一古典版画 + 单点色** | ![02](./skills/editorial-cover/references/style-gallery/02-%E6%B5%85%E7%BA%B8%E5%BA%95%E5%B1%85%E4%B8%AD%E5%8D%95%E4%B8%80%E5%8F%A4%E5%85%B8%E7%89%88%E7%94%BB/%5B16-9%E6%A8%AA%E7%89%88%5D_koe-3decisions.jpg) |
| **03. 暖米色极简静物光影实拍** | ![03](./skills/editorial-cover/references/style-gallery/03-%E6%9A%96%E7%B1%B3%E8%89%B2%E6%9E%81%E7%AE%80%E9%9D%99%E7%89%A9%E5%85%89%E5%BD%B1%E5%AE%9E%E6%8B%8D/%5B5-2%5D_HTy4iQsXYAERjB9.jpeg) | **04. 暗黑实体档案与质感道具** | ![04](./skills/editorial-cover/references/style-gallery/04-%E6%9A%97%E9%BB%91%E5%AE%9E%E4%BD%93%E6%A1%A3%E6%A1%88%E4%B8%8E%E8%B4%A8%E6%84%9F%E9%81%93%E5%85%B7/%5B16-9%E6%A8%AA%E7%89%88%5D_dickie-ai.jpg) |
| **05. 古典雕像 × 现代科技撞色** | ![05](./skills/editorial-cover/references/style-gallery/05-%E5%8F%A4%E5%85%B8%E8%89%BA%E6%9C%AF%E9%9B%95%E5%83%8F%E4%B8%8E%E7%8E%B0%E4%BB%A3%E6%8B%BC%E8%B4%B4/%5B16-9%E6%A8%AA%E7%89%88%5D_24-every-cover2.jpg) | **06. 极简思维模型与黑底几何图表** | ![06](./skills/editorial-cover/references/style-gallery/06-%E6%9E%81%E7%AE%80%E6%80%9D%E7%BB%B4%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%95%B0%E6%8D%AE%E5%9B%BE%E8%A1%A8/%5B16-9%E6%A8%AA%E7%89%88%5D_koe-niche.png) |
| **07. 极简黑白线稿与编辑插画** | ![07](./skills/editorial-cover/references/style-gallery/07-%E6%9E%81%E7%AE%80%E9%BB%91%E7%99%BD%E7%BA%BF%E7%A8%BF%E4%B8%8E%E8%BD%BB%E7%BC%96%E8%BE%91%E6%8F%92%E7%94%BB/%5B1-1%E6%96%B9%E5%9B%BE%5D_26-fs-mental-models.jpg) | **08. 艺术绘画与复古叙事插画** | ![08](./skills/editorial-cover/references/style-gallery/08-%E8%89%BA%E6%9C%AF%E7%BB%98%E7%94%BB%E4%B8%8E%E5%8F%99%E4%BA%8B%E6%8F%92%E7%94%BB/%5B3-2%E4%B8%93%E6%A0%8F%E6%A8%AA%E7%89%88%5D_079_Works%20in%20Progress__How%20the%20world%20wiped%20out%20smallpox%20for%20under%20two%20bil.jpg) |
| **09. 网格极简大字报与涂黑诗** | ![09](./skills/editorial-cover/references/style-gallery/09-%E7%BD%91%E6%A0%BC%E6%9E%81%E7%AE%80%E5%A4%A7%E5%AD%97%E6%8A%A5%E4%B8%8E%E6%B6%82%E9%BB%91%E8%AF%97/%5B3-4%E7%AB%96%E7%89%88%5D_17-austin-blackout.jpeg) | **10. 超现实电影感与纪实摄影** | ![10](./skills/editorial-cover/references/style-gallery/10-%E7%94%B5%E5%BD%B1%E6%84%9F%E7%BA%AA%E5%AE%9E%E4%B8%8E%E5%8E%86%E5%8F%B2%E4%BA%BA%E7%89%A9%E6%91%84%E5%BD%B1/%5B16-9%E6%A8%AA%E7%89%88%5D_mack-weird.jpg) |
| **11. 博主人物特写与视频封面** | ![11](./skills/editorial-cover/references/style-gallery/11-%E5%8D%9A%E4%B8%BB%E4%BA%BA%E7%89%A9%E7%89%B9%E5%86%99%E4%B8%8E%E8%A7%86%E9%A2%91%E5%B0%81%E9%9D%A2/%5B3-2%E4%B8%93%E6%A0%8F%E6%A8%AA%E7%89%88%5D_33-lenny-cover.jpg) | **12. 黑白哲学版画场景（原创 5:2 样图）** | ![12](./screenshots/monochrome-philosophical-engraving-5x2.jpg) |

---

## 内置 134 张海外视觉风格参考图库

仓库内 [`skills/editorial-cover/references/style-gallery/`](./skills/editorial-cover/references/style-gallery/) 已按 **11 个纯净视觉风格目录** 与 **常用画幅前缀（`[5-2]`、`[16-9]`、`[3-2]`、`[1-1]`、`[3-4]`）** 整理收录了 134 张海外高水准封面样例，供 AI Agent 校准光影、材质与留白克制度（详见 [`reference-library.md`](./skills/editorial-cover/references/reference-library.md)）。

> [!NOTE]
> **参考图使用声明**：`style-gallery/` 下的图片**仅作为视觉风格学习与 AI 审美参考使用**，严禁照抄原图构图或内容，也不用于商业二次分发。所有参考图版权归原作者所有，如原作者不希望被收录，请提交 Issue 联系，我们将第一时间移除。

---

## 开源协议

本项目代码与 Skill 提示词规范基于 [MIT License](./LICENSE) 开源。

> 想用自己的 **3D 个人 IP** 画高一致性文中插图？请查看独立配套仓库：[`ai_goge_ip`](https://github.com/Daniel-Sunhelong/ai_goge_ip)

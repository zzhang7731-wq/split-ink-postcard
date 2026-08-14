# 写实·水墨二分明信片 · Split Ink Postcard

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

一个给 AI 编程/agent 工具用的图像生成 skill：把任意照片变成**竖向二分构图的哑光米白明信片**——上半区零改动保留写实摄影原貌，下半区把同一片景物水墨扁平重构为极简几何形态，底部居中排衬线英文标题 + 无衬线英文描述。

> 上半写实、下半水墨、几何重构、色彩复刻、留白克制、底部排版。

## 效果

（示例图见 `examples/`——建筑、山水、城市三类示例。）

## 安装

**Kimi Code / Claude Code / Codex 等 agent 工具**：把本仓库的 `SKILL.md` 复制到你的 skills 目录（如 `~/.kimi-code/skills/split-ink-postcard/`），agent 会在你说"把这张照片做成写实水墨二分"时自动调用。

**任何生图工具（通义万相 / 即梦 / 豆包 / ChatGPT / Midjourney 等）**：不用安装，直接按下面的配方手写 prompt。

## 用法（30 秒版）

1. 选一张照片，写下三行：画面有哪些景物 / 原生主色是哪两个 / 主体是什么
2. 给每个景物定几何形态：山→三角形、楼→矩形、树→圆（分层平涂 + 毛笔淡墨晕染）
3. 定底部文案：衬线英文标题（从主体命名）+ 更小无衬线英文描述
4. 按模板拼 prompt：

**中文（通义万相 / 即梦 / 豆包等国内模型）：**

```
竖向二分构图，哑光米白画册明信片。上半区严格保留高清写实摄影风景原貌，完全沿用原始景物空间布局、物理轮廓及原生低饱和度配色，零改动，维持原生光影质感。下半区为米色留白区域，置入水墨扁平重构插画，提取上半部分全部景物，解构为极简几何形态，分层平涂的柔和色块，结合毛笔淡墨晕染笔触，摒弃锐利硬边，严格复刻原图整体色彩调性，剔除所有细碎纹理、冗余杂物及复杂光影，仅保留纯粹结构神韵。画面最底端底部居中排版，首行为优雅衬线手写体英文标题，次行为字号更小的无衬线英文描述短句。整体基于米白哑光特种纸底色，大面积留白，极简主义东方建筑风景研究版式，干净克制高级学术感，无任何多余装饰元素
```

**英文（Midjourney / Stable Diffusion 原版）：**

```
vertical split composition, matte off-white art postcard, upper half strictly preserve the original high-resolution photographic landscape, keep the original spatial layout, physical contours and native low-saturation colors unchanged, maintain the original light and shadow quality, lower half a beige blank area with a flat ink-reconstructed illustration, extract all scenery from the upper half, deconstruct into minimal geometric forms, layered flat soft color blocks, soft brush ink wash strokes, eliminate all sharp hard edges, strictly reproduce the original overall color palette, remove all fine textures, redundant clutter and complex light and shadow, keep only the pure structural essence, bottom of the image centered at the bottom, first line an elegant serif handwritten-style English title, second line a smaller sans-serif English description phrase, matte off-white specialty paper, large white space, minimalist Eastern architectural landscape study layout, clean restrained premium academic feel, no extra decorative elements
```

完整规则（决策优先级、几何化推导、文案排版、纠偏表、质量门）见 `SKILL.md`。

## 核心规则速览

- **二分构图**：竖向上下二分是硬结构，上半写实、下半水墨
- **上半零改动**：布局、轮廓、配色、光影一样不改
- **下半几何重构**：景物解构成极简几何，分层平涂 + 毛笔淡墨晕染，无锐利硬边
- **色彩复刻**：下半严格复刻原图整体调性，不引入新色
- **留白克制**：米白哑光底，大面积留白，无多余装饰
- **底部排版**：衬线英文标题 + 更小无衬线英文描述（必须英文，中文会乱码）

## 关联

本 skill 是 `surreal-pop-collage`（超现实波普拼贴）的**构图重构变体**。需要「内容改造」（换背景+一个巨物）见 surreal-pop-collage；需要「媒介转换」（速写淡彩）见 ink-sketch-marker-wash。

## License

MIT

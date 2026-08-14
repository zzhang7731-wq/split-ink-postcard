---
name: split-ink-postcard
description: 把照片变成竖向二分构图的哑光米白明信片——上半区零改动保留高清写实摄影原貌，下半区米色留白中把景物水墨扁平重构为极简几何形态，底部居中文案为衬线英文标题+无衬线英文描述。当用户想要写实水墨二分、上下分屏明信片、东方建筑风景研究版式、极简学术感海报、写实照片+水墨重构并置时使用。是 surreal-pop-collage / ink-sketch-marker-wash 的构图重构变体。
---

# 写实·水墨二分明信片 Split Ink Postcard

**上半写实、下半水墨、几何重构、色彩复刻、留白克制、底部排版。**

一张竖向二分的米白明信片：上半区是原图风景的零改动写实摄影，下半区把同一片景物解构成极简几何水墨——同一景物，两种存在方式，靠一条水平分界线并置。

和前两个 skill 的区别：surreal-pop-collage 是「内容改造」（换背景+一个巨物），ink-sketch-marker-wash 是「媒介转换」（整体换成速写线条），本 skill 是「构图重构」——不改内容、不换整体媒介，而是把一张图劈成上下两半，上半保留写实、下半抽象成水墨几何。

## 决策优先级（冲突时按此顺序）

1. **二分构图**——竖向上下二分是硬结构，上半写实、下半水墨，比例失衡即失败
2. **上半零改动**——上半区严格保留原图：空间布局、物理轮廓、原生低饱和度配色、光影质感，一样不改
3. **下半几何重构**——下半把上半的景物解构成极简几何，分层平涂 + 毛笔淡墨晕染，彻底无锐利硬边
4. **色彩复刻**——下半严格复刻原图整体色彩调性，不引入新色
5. **留白克制**——米白哑光底，大面积留白，无多余装饰元素
6. **底部排版**——底部居中，衬线英文标题 + 更小无衬线英文描述

## 授权与隐私

- 用户给了照片并要求生成/改造，即视为已授权调用生图服务，不再追问
- 只把最终 prompt 和参考图发给生图服务；不传播、不另存用户原图

## 第一步：场景卡

读原图，逐项写下：

- **景物清单**：画面里有哪些景物（山/楼/树/水/桥…），这是下半要逐个解构成几何的素材
- **原生色**：2–3 个主色（下半要复刻的调性来源）
- **画面主体**：最核心的那一个景物（英文标题的命名来源）
- **构图形状**：原图是横构图还是竖构图（决定二分后上下半各自的比例感）

## 第二步：下半几何重构推导

对第一步列出的每个景物，定它的几何对应形态：

| 景物 | 几何化方向 |
|------|-----------|
| 山/坡 | 三角形、层叠钝角色块 |
| 楼/塔 | 矩形、竖条 |
| 树/植被 | 圆、椭圆、柱 |
| 水/路 | 水平色带 |
| 云/天 | 大面积留白 |

规则：
- 分层平涂，柔和色块，不做渐变、不做立体
- 毛笔淡墨晕染笔触做边缘过渡，彻底摒弃锐利硬边
- **剔除**：细碎纹理、冗余杂物、复杂光影——只留结构神韵
- 色彩严格来自原图，不复刻就推倒重来

## 第三步：底部文案

- **首行（标题）**：优雅衬线手写体英文，从画面主体命名（如建筑名、地名、景物名，或一句诗意短语）
- **次行（描述）**：字号更小的无衬线英文短句，补充一句氛围或地点说明
- 两条都放**画面最底端、底部居中**
- 必须英文——中文进 prompt 必乱码

## Prompt 编译器（中英双语）

### 中文版（通义万相 / 即梦 / 豆包等国内模型）

正向：
```
竖向二分构图，哑光米白画册明信片。上半区严格保留高清写实摄影风景原貌，完全沿用原始景物空间布局、物理轮廓及原生低饱和度配色，零改动，维持原生光影质感。下半区为米色留白区域，置入水墨扁平重构插画，提取上半部分全部景物，解构为极简几何形态，分层平涂的柔和色块，结合毛笔淡墨晕染笔触，摒弃锐利硬边，严格复刻原图整体色彩调性，剔除所有细碎纹理、冗余杂物及复杂光影，仅保留纯粹结构神韵。画面最底端底部居中排版，首行为优雅衬线手写体英文标题，次行为字号更小的无衬线英文描述短句。整体基于米白哑光特种纸底色，大面积留白，极简主义东方建筑风景研究版式，干净克制高级学术感，无任何多余装饰元素
```

### 英文版（Midjourney / Stable Diffusion 原版）

```
vertical split composition, matte off-white art postcard, upper half strictly preserve the original high-resolution photographic landscape, keep the original spatial layout, physical contours and native low-saturation colors unchanged, maintain the original light and shadow quality, lower half a beige blank area with a flat ink-reconstructed illustration, extract all scenery from the upper half, deconstruct into minimal geometric forms, layered flat soft color blocks, soft brush ink wash strokes, eliminate all sharp hard edges, strictly reproduce the original overall color palette, remove all fine textures, redundant clutter and complex light and shadow, keep only the pure structural essence, bottom of the image centered at the bottom, first line an elegant serif handwritten-style English title, second line a smaller sans-serif English description phrase, matte off-white specialty paper, large white space, minimalist Eastern architectural landscape study layout, clean restrained premium academic feel, no extra decorative elements
```

## 纠偏（最多重生成一次，只修观察到的失败）

- **上下没劈开 / 比例失衡** → 强化「竖向二分构图」，明确上下各占一半
- **下半还是写实照片、没几何化** → 强化「解构为极简几何形态、分层平涂」
- **下半色彩和上半不一致** → 强化「严格复刻原图整体色彩调性」
- **出现中文乱码 / 文字错位** → 文字必须是英文，且「底部居中」
- **下半有锐利硬边 / 太立体** → 强化「摒弃锐利硬边、毛笔淡墨晕染、无渐变」
- **太满 / 装饰元素多** → 强化「大面积留白、无任何多余装饰元素」

## 硬禁忌

上半区被改动；下半几何化不彻底（仍是写实）；下半色彩脱离原图调性；锐利硬边；渐变/立体阴影；中文文字进 prompt（必乱码，用英文）；文字不在底部居中；多余装饰元素；上下比例失衡。

## 质量门（交付前逐项过）

- 竖向二分构图明确、上下比例恰当？
- 上半是零改动的写实原貌（布局/轮廓/配色/光影没动）？
- 下半是几何重构（平涂色块 + 淡墨晕染，无硬边）？
- 下半色彩复刻了原图调性？
- 底部居中有衬线英文标题 + 更小无衬线英文描述？
- 整体米白哑光、大面积留白、极简东方学术感、无多余装饰？

## 输出格式

默认只返回：生成的图 + 1–2 句说明（几何化思路 + 文案来源，不暴露完整 prompt）。用户明确要求时才附 prompt。

## 关联

本 skill 是 `surreal-pop-collage` 的构图重构变体。需要「内容改造」超现实拼贴见 `surreal-pop-collage`；需要「媒介转换」速写淡彩见 `ink-sketch-marker-wash`；需要拼贴海报见 `cutout-collage-poster`。

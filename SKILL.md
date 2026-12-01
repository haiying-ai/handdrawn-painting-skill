---
name: handdrawn-painting-skill
description: 生成具有真实人工手绘质感的画作（水墨写意、油画、水彩、水粉、版画等）。当用户要求"画一幅……""水墨画，泰山之巅""油画，上海的雪""手绘一幅……"或指定画种+主题时使用。基于 11 幅手绘原作的风格拆解，强调可见笔触、媒材痕迹、留白与"似与不似之间"的东方美学，避免 AI 光滑塑料感。
agent_created: true
---

# 手绘感画作生成（Handdrawn Painting）

## Overview

Generate a finished, hand-painted artwork from a short instruction such as "水墨画，泰山之巅" or "油画，上海的雪". The output must read as a human-made painting — visible brushwork, paper/canvas texture, ink bleed, imperfect edges — never as a smooth, airbrushed, AI-rendered image. Only borrow style and technique from reference works; never reproduce their subjects, compositions, or signatures.

## Core Principles

- **媒材痕迹优先**：笔触、水痕、颜料堆积、纸纹、刀痕是"手绘感"的生命线，优先级高于题材细节的精确。
- **只参考不照抄**：参考图仅用于校准风格、笔法、色调和虚实关系。生成新画面时，主体、构图、场景必须原创。
- **似与不似之间**：追求神韵与意境，不追求照片级还原。适度省略、变形、留白是优点，不是错误。
- **一画一世界**：根据画种选择不同的技法和质感语言，不要把水墨画成水彩，也不要把版画涂成油画。
- **纯文本也能成立**：本 skill 的风格约束写在提示词里，不依赖参考图。即使完全不传图，只要技法和负向词写足，依然能画出手绘感。

## Workflow

### Step 1 — 解析指令

Extract from the user's request:

1. **画种 / 媒介**：水墨/国画/写意 → 水墨；油画/油墨画/油彩 → 油画；水彩 → 水彩；水粉/丙烯 → 水粉；版画/木刻/黑白木刻 → 版画。
2. **主题与场景**：地名、季节、天气、时间、人物或事件。
3. **情绪 / 意境**：苍茫、清幽、喧闹、孤寂、喜庆、静谧等。
4. **画幅比例**：立轴/竖幅 → 约 `3:4`；横幅/联画 → 约 `16:9` 或 `3:2`；方形 → `1:1`。未指定时按题材惯例推断（山水、人物立像偏竖幅；城市、群像、风景偏横幅），并把推断结果在回复中说明。

If the medium is absent, infer from the subject (tradition/山水/古迹 → 水墨；都市/生活场景 → 水彩或油画) and proceed; do not stall with questions unless the ambiguity materially changes the result.

### Step 2 — 加载风格资料

Read `references/style-guide.md` for the style anatomy and the master-technique notes. Read `references/prompt-templates.md` when assembling the generation prompt. These files contain the 11 reference works' breakdown, the Qi Baishi notes, per-medium prompt skeletons, and the negative-prompt list.

### Step 3 — 组装提示词

Build one prompt in this order:

1. 主体与场景（含季节、天气、时间、视角）
2. 构图与虚实（主次、留白、疏密、视线引导）
3. 画种与技法（皴擦点染 / 厚涂刮刀 / 湿画法晕染 / 刀刻排线）
4. 手绘质感（笔触、纸纹、水痕、颜料厚度、边缘不规整）
5. 意境与情绪（一两个词，不要堆砌）
6. 负向约束（见 `references/prompt-templates.md`）

中文提示词可直接使用；英文技术词（ink wash, gouache, impasto, woodcut 等）可保留以提高识别度。提示词控制在 150–300 字，避免关键词堆砌导致风格冲突。

**关键**：偏写实的模型默认会往照片走。必须同时写死"画种 + 媒材痕迹 + 概括取舍"，并加 `photo realistic / airbrushed / 3D render / clean illustration` 等强负向词，否则会生成精修人像而非一幅画。

### Step 4 — 选择参考图并生成

- **参考图是可选的**。若 `assets/references/` 中有自备图片，挑 1–3 张画种匹配的传入生图工具，并把相似度/保真度设为低值，提示词中写明 "inspired by brushwork and texture only, do not copy the composition or subject"。
- 若没有参考图、用户要求完全原创、或主题与所有参考图差异过大，**直接用纯文本生成**——本仓库 `examples/` 中的示例作品全部是纯文本生成的。
- 调用生图工具前，先告知用户本次生成的预计消耗（不同平台计费不同，不要写死数值）。
- 以实际所用工具的参数为准设置尺寸与质量；建议竖幅约 `1024x1536`、横幅约 `1536x1024`、方形 `1024x1024`。
- 若工具支持多图参考，用低保真档；**不要为了提高相似度调高保真度**，那会复制原作构图。

### Step 5 — 交付与迭代

- Save the image to the workspace (default `generated-images/`, or the user's requested directory).
- Present the image file to the user, followed by a 1–3 sentence note: chosen medium, composition logic, and how the hand-painted feel was achieved.
- On revision requests, change **one** dimension at a time (构图 / 色调 / 笔触强度 / 留白比例).
- If the user asks for a caption/title inside the picture, specify the exact characters, its position, and its hand-drawn medium. Chinese text is error-prone in image models — always verify the result and fix garbled glyphs afterwards.

## Resources

- `references/style-guide.md` — 11 幅参考图的风格拆解、手工感检查清单、齐白石与大写意技法要点。
- `references/prompt-templates.md` — 分画种提示词模板、负向提示词、完整示例（泰山之巅 / 上海的雪）。
- `assets/references/` — **可选**，用于放自备的风格参考图。本仓库默认不含任何第三方图片，原因见 `assets/references/README.md`。
- `examples/` — 用本 skill 生成的示例作品缩略图（AI 生成内容）。

# 手绘感画作生成 · Handdrawn Painting Skill

> 让 AI 生成的画，看起来像人画的。
>
> Make AI-generated artwork read as a real painting — visible brushwork, paper grain, ink bleed, imperfect edges — instead of a smooth, airbrushed render.

[English overview](#english) · [效果展示](#效果展示) · [安装](#安装) · [用法](#用法)

---

## 这是什么

一个 [WorkBuddy](https://www.workbuddy.cn/) Skill：把「水墨画，泰山之巅」「油画，上海的雪」这类一句话指令，变成一幅有真实手绘质感的成品画。

它解决的不是「画得像不像」，而是**AI 生图那股塑料味**——过于平滑的渐变、矢量般闭合的边缘、平均分布的细节、对称的海报感构图。这套方法把「媒材痕迹」放在第一位：笔触走向、水痕边界、纸纹布纹、颜料厚薄、刀刻崩口，以及「没画完就很好」的松弛感。

核心美学来自齐白石的「作画妙在**似与不似之间**」——追求神韵，不追求照片级还原。

## 效果展示

![八幅城市地标手绘作品](examples/gallery.jpg)

八张示例均为**纯文本生成、未传任何参考图**，覆盖四种画种与不同时段：

| # | 作品 | 画种 | 时段 |
|---|---|---|---|
| 01 | 上海 · 东方明珠 | 厚涂油画 | 黄昏 |
| 02 | 北京 · 天安门 | 厚涂油画 | 清晨 |
| 03 | 深圳 · 平安金融中心 | 黑白木刻 | 正午 |
| 04 | 杭州 · 西湖雷峰塔 | 水墨写意 | 春日烟雨 |
| 05 | 西藏 · 布达拉宫 | 厚涂油画 | 晴朗上午 |
| 06 | 中国香港 · 维多利亚港 | 黑白木刻 | 夜景 |
| 07 | 西安 · 古城墙 | 水墨写意 | 冬雪初霁 |
| 08 | 重庆 · 洪崖洞 | 厚涂油画 | 夜景 |

单张原图（800px 缩略）见 [`examples/`](examples/)。

> 组图经验：别把每张都设成傍晚。按每座地标最出彩的时段错开，冷暖明暗才有节奏。

## 五条核心原则

1. **媒材痕迹优先** — 笔触、水痕、颜料堆积、纸纹、刀痕，优先级高于题材细节的精确。
2. **只参考不照抄** — 参考图只用于校准风格，主体、构图、场景必须原创。
3. **似与不似之间** — 适度省略、变形、留白是优点，不是错误。
4. **一画一世界** — 水墨别画成水彩，版画别涂成油画。
5. **纯文本也能成立** — 风格约束写在提示词里，不依赖参考图。

## 目录结构

```
SKILL.md                       Skill 入口：指令解析、五步工作流、迭代原则
references/
  style-guide.md               11 幅参考作品的风格拆解、手绘感检查清单、齐白石技法
  prompt-templates.md          分画种提示词模板、负向词清单、完整示例
assets/references/             可选：自备参考图（默认不含第三方图片）
examples/                      示例作品缩略图 + 总览拼图
```

## 安装

把整个目录复制到 WorkBuddy 的用户级 skills 目录：

```bash
git clone https://github.com/haiying-ai/handdrawn-painting-skill.git
cp -r handdrawn-painting-skill ~/.workbuddy/skills/
```

Windows（Git Bash）：

```bash
cp -r handdrawn-painting-skill "C:/Users/$USERNAME/.workbuddy/skills/"
```

重启会话后即可通过「画一幅……」触发。

**非 WorkBuddy 用户也能用**：`SKILL.md` 里是纯方法论，`references/prompt-templates.md` 是可直接复制的提示词模板——把内容贴进任何支持中文提示词的生图工具（GPT-Image、Midjourney、SDXL 等）都适用。

## 用法

```
水墨画，泰山之巅
油画，上海的雪
画一幅上海的滴水湖
帮我画一组城市地标，水墨和油画各来几张，时段错开
```

不指定画种时，会按题材推断：山水古迹 → 水墨，都市生活 → 水彩或油画；不指定画幅时，山水人物偏竖幅、城市风景偏横幅，推断结果会明确告知。

### 一个容易踩的坑

偏写实的模型（如 GPT-Image 2.6）默认往**照片**走。只写「真实皮肤、胶片颗粒、浅景深」会生成精修人像而不是一幅画。必须同时写死三件事：

- **画种**（水墨 / 厚涂油画 / 透明水彩 / 黑白木刻）
- **媒材痕迹**（水痕、刮刀痕、纸纹、颜料厚度、边缘毛糙）
- **概括取舍**（背景寥寥数笔、色块不匀有覆盖透底、局部留白）

再配强负向词：`photo realistic, airbrushed, 3D render, clean illustration, tidy neat coloring, evenly distributed details`。

### 画面题字

若要在画角写「城市 · 地标」这类小字，提示词里必须写清**具体内容、位置、排列方向（横排/竖排）、以及手绘媒材质感**（毛笔行书 / 画笔蘸颜料 / 刀刻白字），并加 `printed font` 负向词。实测中文题字可以一次写对，但**生成后务必逐张检查**，错字用书法字体叠加修正。

## 关于参考图与版权

本仓库**不附带**最初那 11 幅手绘原作的图片——它们的著作权不属于本项目，公开发布会构成再分发风险。公开的是文字化的风格拆解，这部分是原创分析，且已足够支撑使用。

需要自备参考图的话，见 [`assets/references/README.md`](assets/references/README.md)。该项目 `examples/` 中的 8 张示例作品全部为纯文本生成，证明去掉参考图不影响效果。

## AI 生成内容声明

`examples/` 中的图片为 AI 生成内容，仅作效果展示。在小红书、抖音等平台发布同类图片时，请按平台要求做好 AI 生成标识。

## English

A WorkBuddy Skill that turns a one-line instruction ("ink wash, summit of Mount Tai") into a finished artwork with genuine hand-painted texture. It targets the common failure mode of AI image generation — smooth gradients, plastic surfaces, vector-clean edges, symmetric poster-like composition — by enforcing visible brushwork, medium-specific technique, deliberate omission, and strong negative prompts.

The method is distilled from 11 hand-painted reference works and Qi Baishi's "between likeness and unlikeness" aesthetic, but **no third-party images are redistributed**: the reference works are documented as textual style analysis only. All 8 example images in `examples/` were generated **text-only, with zero reference images**, showing the prompts work stand-alone.

`SKILL.md` is a plain methodology document and `references/prompt-templates.md` contains copy-paste prompt skeletons, so the content is usable with any text-to-image tool, not just WorkBuddy.

## License

[MIT](LICENSE) © 2026 haiying-ai

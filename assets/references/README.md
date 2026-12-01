# 关于参考图

**本目录默认为空，仓库不附带任何第三方图片。**

这套 skill 最初是从 11 幅手绘原作（水墨立轴、市井油画、水彩速写、黑白木刻等）中提炼出风格方法的。但那些原作的著作权不属于本项目，公开发布会构成再分发风险，因此只公开**文字化的风格拆解**（见 `references/style-guide.md`），不公开图片本身。

## 需要参考图时怎么办

如果你自己拥有可用图片（自己拍的、已获授权的、或公有领域作品），把它们放进本目录，按画种命名即可：

```
01-ink-landscape-scroll.jpg
02-ink-landscape-temple.jpg
03-oil-market-cooking.jpg
04-watercolor-library.jpg
05-watercolor-paddleboard.jpg
06-watercolor-harbor-diptych-a.jpg
07-watercolor-harbor-diptych-b.jpg
08-oil-mountain-terrace.jpg
09-watercolor-fish-lanterns.jpg
10-woodcut-workers.jpg
11-oil-golden-fields.jpg
```

`references/style-guide.md` 的表格和 `references/prompt-templates.md` 的示例里引用的就是这组文件名。调用时以**低保真度**传入 1–3 张画种匹配的图，只借笔触与肌理，不要复制构图与主体。

## 不传图也完全可以

风格约束都写在提示词里，核心是「画种 + 媒材痕迹 + 概括取舍 + 强负向词」。本项目 `examples/` 里的 8 张城市地标作品**全部是纯文本生成的、没有传任何参考图**，手绘质感依然成立。

## 加入 git 前请确认

本目录已被 `.gitignore` 排除，避免误提交受版权保护的图片。确认你拥有授权后再决定是否纳入版本控制。

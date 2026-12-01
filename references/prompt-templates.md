# 提示词模板与示例

生成提示词时按以下骨架填写；方括号内容按用户指令替换。

> 注：本仓库不附带参考图原图。示例末尾列出的文件名仅为「自备参考图时的建议命名」，不传参考图、直接纯文本生成同样有效（本项目的示例作品即全部为纯文本生成）。

## 通用骨架

```
[主体与场景]，[季节/天气/时间/视角]。
构图：[主次关系、留白位置、疏密、视线引导]。
画种：[水墨写意 / 厚涂油画 / 透明水彩 / 黑白木刻]，[对应技法词]。
质感：[可见笔触方向、纸纹/布纹、水痕与渗色、颜料厚薄、边缘不规整]。
意境：[1–2 个情绪词]。
风格约束：hand-painted by a human artist, original composition, inspired by traditional Chinese painting brushwork only, [do not copy any reference image].
避免：[从负向清单中挑最相关的 5–8 条]。
```

## 分画种模板

### 水墨 / 写意

```
[主题]，[时间天气]。竖幅立轴构图，[近景/中景/远景]层次，大面积留白作云水，主体偏于一侧。
中国水墨写意，浅绛设色，中锋与侧锋并用，干笔皴擦、浓墨点苔，墨分五色，宣纸自然渗化。
可见笔触与墨色浓淡变化，边缘有断续渗化，局部留白，非对称。
意境：[苍茫/清幽/雄浑]。
hand-painted ink wash on xuan paper, original composition, no text, no signature, no watermark.
避免：smooth digital gradient, 3D render, photo realistic, cartoon, anime, even outlines, HDR, watermark, garbled Chinese characters, signature.
```

### 油画 / 油墨画

```
[主题]，[光线与天气]。横幅构图，[前景/中景]引导视线，[视觉中心]以暖色点睛。
布面油画，厚涂 impasto，刮刀痕迹，短促可见的笔触，画布纹理，颜料有厚度，色块松动。
灰调统一中有一小块亮色，边缘不规整，非对称，保留手绘的概括与取舍。
意境：[静谧/质朴/喧嚣]。
hand-painted oil painting on canvas, original composition, no text, no watermark.
避免：airbrushed smooth surface, plastic texture, 3D render, photo realistic, vector art, flat digital fill, overly sharp edges, watermark, signature, logo.
```

### 水彩 / 水粉

```
[主题]，[季节天气]。横幅/竖幅构图，[大片留白或水面]，主体不必居中。
透明水彩，湿画法 wet-on-wet 晕染，水痕边缘，纸纹颗粒，颜色自然沉淀，留白作高光。
笔触松动、色块不匀，边缘有渗化与手撕毛边感，非对称。
意境：[清新/静谧/烟火气]。
hand-painted watercolor on rough paper, original composition, no text, no watermark.
避免：smooth gradient, digital airbrush, 3D render, flat even fill, cartoon, anime, photo realistic, neon colors, watermark, signature.
```

### 黑白木刻 / 版画

```
[主题]。横幅构图，黑白块面强烈对比，[主体]占据视觉中心，斜线排布制造动势。
黑白木刻版画，三角刀与圆口刀刻痕，交叉排线，点刻，刀法有断续与崩口，高对比黑白。
手工刀法的秩序感，边缘有手工刻制的微小不齐，非对称。
handmade black and white woodcut print, original composition, no text, no watermark.
避免：gray airbrushed shading, photorealism, digital halftone, 3D render, smooth gradient, cartoon, watermark, signature.
```

## 负向提示词总清单（按画种挑选）

```
AI generated, digital painting, 3D render, CGI, octane render, Unreal Engine,
airbrushed, plastic, smooth gradient, overly sharp, HDR, photo realistic,
vector art, flat icon, cartoon, anime, chibi, pixel art,
perfect symmetry, centered composition, evenly distributed details,
watermark, text, logo, signature, garbled Chinese characters, frame,
copy of reference image, exact same composition as reference
```

## 完整示例

### 示例 A：「水墨画，泰山之巅」

```
泰山之巅，清晨云海日出。竖幅立轴构图，近景松树与山径偏左下，中景群峰叠峙，远景隐入云海，上方留出大片空白。
中国水墨写意，浅绛设色，中锋勾轮廓、侧锋干笔皴擦山石，浓墨点苔，墨分五色，宣纸自然渗化。
笔触清晰可辨，山体边缘有断续与墨色晕开，云水全用留白，非对称。
意境：雄浑、苍茫。
hand-painted ink wash on xuan paper, original composition, no text, no signature, no watermark.
避免：smooth digital gradient, 3D render, photo realistic, cartoon, even outlines, HDR, watermark, garbled Chinese characters.
```
尺寸：`1024x1536`。参考图：`01-ink-landscape-scroll.jpg`、`02-ink-landscape-temple.jpg`（低相似度，仅借鉴笔法与留白）。

### 示例 B：「油墨画，上海的雪」

```
上海外滩雪夜，黄浦江对岸的万国建筑群与轮渡，细雪飘落，地面湿滑反光。横幅构图，前景江面深色大片留白，中景建筑灯光成暖黄点，天空压低。
布面油画，厚涂 impasto，刮刀与短笔触并用，画布纹理清晰，颜料堆叠有厚度。
冷蓝灰调统一，灯光暖黄点睛，边缘松动画得概括，非对称，保留手绘取舍。
意境：静谧、清冷中带暖意。
hand-painted oil painting on canvas, original composition, no text, no watermark.
避免：airbrushed smooth surface, plastic texture, 3D render, photo realistic, neon lights, overly sharp, watermark, signature.
```
尺寸：`1536x1024`。参考图：`06-watercolor-harbor-diptych-a.jpg`（仅借鉴夜色与水面反光）、`11-oil-golden-fields.jpg`（仅借鉴厚涂笔触）。

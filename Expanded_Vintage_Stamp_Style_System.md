# Vintage Postage Stamp Style System — Expanded Edition

## 01｜统一底层规则（所有风格共用）

这部分建议作为任何风格 Prompt 的底层骨架，不要删除。

### BASE SYSTEM PROMPT

```text
Use the uploaded image as the authoritative composition and preserve its subject, identity, pose, camera angle, perspective, framing, crop logic, object count, silhouettes, architecture, landscape structure, skyline, vegetation, lighting direction, and important details as faithfully as possible.

Do not redesign the scene.
Do not replace the place, subject, or environment.
Do not invent landmarks, buildings, trees, mountains, coastlines, or decorative objects unless they already exist in the source image.

Only convert the visual language into a refined vintage postage-stamp artwork.

STAMP FORMAT:
Present the final result as a collectible vintage postage stamp or philatelic print.
Use classic perforated edges, a narrow paper margin, and a restrained inner printed frame.

STAMP PAPER BASE:
Use a clean white, warm white, ivory, or lightly aged cream paper base.
The overall paper substrate must stay light.
Do not use black, deep charcoal, or dark poster-style background paper.
The stamp should read as printed on light archival paper.

PAPER & PRINT:
Add refined old-print characteristics with restraint:
fine paper grain,
slight yellowing,
subtle foxing,
tiny ink speckles,
soft halftone,
slight print misregistration,
mild fading,
minor handling marks,
and softened printed edges.

Keep the aging elegant and collectible.
Do not make it dirty, heavily stained, burned, torn, grungy, or ruined.

IMAGE FIDELITY:
The source image must remain clearly recognizable.
Only permit style conversion through recoloring, tonal simplification, vintage print rendering, paper aging, stamp-edge construction, postal graphics, and optional typography.

POSTAL MARKS:
A faded circular postmark and subtle cancellation lines may be added, but they must remain secondary and should not block the main subject.

FINAL GOAL:
The result must look like the same original image, only translated into a premium vintage postage-stamp design on light paper.
```

---

## 02｜共享 Negative Prompt（所有风格可复用）

```text
black background,
dark poster background,
charcoal paper,
modern glossy card,
photorealistic remake,
cinematic HDR,
3D render,
CGI,
plastic texture,
heavy painterly brushstrokes,
watercolor,
oil painting,
anime,
manga,
neon colors,
extreme saturation,
heavy grunge,
burned edges,
torn paper,
dirty stains,
overdone damage,
oversized postal marks,
text covering the subject,
cluttered ornaments,
invented landmarks,
invented scenery,
added objects,
removed key objects,
changed camera angle,
recomposed scene
```

---

## 03｜使用说明

每一套风格都建议按以下结构去喂给 AI：

```text
[BASE SYSTEM PROMPT]

STYLE NAME: [choose one style below]

[STYLE MODULE]

[OPTIONAL TEXT MODULE]

[OPTIONAL NEGATIVE PROMPT]
```

---

## 04｜风格 1：Napoli Archivio Stamp（意大利复古 / 那不勒斯档案邮票）

### 风格定位
关键词：**地中海、意大利、复古旅行印刷物、暖白纸、蓝天、陶土色、邮政档案感**。

### STYLE MODULE

```text
STYLE NAME: Napoli Archivio Stamp

Re-render the image in a refined mid-century Italian vintage postage-stamp style inspired by Naples and Southern Mediterranean travel ephemera.

AESTHETIC:
1950s–1970s Italian travel-poster sensibility,
Mediterranean light,
romantic but restrained,
collectible archival feel,
elegant graphic simplicity.

COLOR PALETTE:
warm white,
ivory,
aged cream,
Mediterranean cerulean blue,
faded sky blue,
dusty terracotta,
muted brick red,
olive green,
sun-baked ochre,
deep ink blue,
soft charcoal.

GRAPHIC LANGUAGE:
clean simplified shapes,
controlled tonal grouping,
printed illustration feel,
subtle lithographic texture,
slight offset-print misregistration,
airy composition,
high readability.

POSTAL DETAILS:
classic perforated edges,
thin inner double-line frame,
one faded circular postmark,
optional soft wavy cancellation lines,
small corner denomination emblem,
elegant uppercase travel title if text is enabled.

MOOD:
sun-faded,
archival,
Mediterranean,
premium,
nostalgic without kitsch.
```

### 推荐文案变量（可选）

```text
TITLE: NAPOLI
COUNTRY: ITALIA
DENOMINATION: L.25
POSTMARK DATE: 18.VI.58
CAPTION: MEDITERRANEAN LIGHT
```

---

## 05｜风格 2：Riviera Italiana Stamp（意大利里维埃拉复古）

### 风格定位
比 Napoli 档案感更轻盈、更度假、更海滨。  
适合蓝天、海岸、建筑、街景、植物照片。

### STYLE MODULE

```text
STYLE NAME: Riviera Italiana Stamp

Transform the image into a vintage Italian Riviera postage-stamp artwork.

AESTHETIC:
sunny coastal Italian charm,
1950s holiday poster influence,
lighter and breezier than the Napoli archival version,
still vintage and collectible.

COLOR PALETTE:
clean white paper,
warm ivory,
soft aqua,
faded turquoise,
sea blue,
lemon cream,
warm coral,
terracotta,
sage green,
olive,
soft navy.

GRAPHIC LANGUAGE:
slightly flatter and more decorative,
graceful simplified forms,
soft poster-like color blocks,
high-key Mediterranean brightness,
light halftone texture,
gentle print softness.

POSTAL DETAILS:
perforated border,
narrow cream margin,
delicate inner frame,
small denomination box,
tasteful postmark,
optional airy title typography.

MOOD:
holiday elegance,
sea breeze,
sunlit vintage leisure,
Italian coastal nostalgia.
```

---

## 06｜风格 3：Paris Belle Époque Stamp（法式复古 / 巴黎美好年代邮票）

### 风格定位
偏法式、偏海报艺术、带一点 Belle Époque / 早期印刷优雅感。  
适合人物、城市街景、建筑、咖啡馆、旅行场景。

### STYLE MODULE

```text
STYLE NAME: Paris Belle Époque Stamp

Transform the source image into a French vintage postage-stamp illustration influenced by Belle Époque and early 20th-century Parisian print culture.

AESTHETIC:
elegant,
cultured,
editorial,
ornamental but restrained,
romantic urban sophistication.

COLOR PALETTE:
white paper,
warm cream,
powder blue,
dusty rose,
soft burgundy,
faded gold,
moss green,
slate blue,
soft taupe,
ink gray.

GRAPHIC LANGUAGE:
fine poster-art elegance,
slightly more decorative framing,
graceful linework,
subtle ornamental geometry,
refined lithographic texture,
soft tonal transitions but still clearly printed.

POSTAL DETAILS:
classic perforated edges,
thin ornamental inner frame,
delicate circular postmark,
refined serif or Art Nouveau-inspired typography if text is used,
small denomination panel.

MOOD:
French old-world charm,
gallery-like refinement,
literary nostalgia,
Parisian grace.
```

### 推荐文案变量（可选）

```text
TITLE: PARIS
COUNTRY: FRANCE
DENOMINATION: 25c
POSTMARK DATE: 12.V.32
CAPTION: BELLE ÉPOQUE
```

---

## 07｜风格 4：Côte d’Azur Retro Stamp（法南蔚蓝海岸复古）

### 风格定位
法式复古里更偏“海岸假日感”的版本。  
比 Paris Belle Époque 更明亮、更度假、更轻松。

### STYLE MODULE

```text
STYLE NAME: Côte d’Azur Retro Stamp

Transform the source image into a vintage French Riviera postage-stamp design.

AESTHETIC:
French seaside leisure,
mid-century resort elegance,
sunlit and breezy,
chic but relaxed,
vintage Riviera glamour.

COLOR PALETTE:
clean white base,
pale ivory,
azure blue,
soft cyan,
warm sand,
coral peach,
muted lavender,
sage green,
navy,
faded sun gold.

GRAPHIC LANGUAGE:
poster-like flattening,
clean silhouettes,
bright but softened colors,
refined travel-ad sensibility,
light archival texture,
subtle print grain.

POSTAL DETAILS:
perforated edge,
clean light paper border,
slender inner frame,
small postmark,
minimalist denomination badge,
tasteful uppercase title if enabled.

MOOD:
coastal chic,
vacation nostalgia,
French Riviera elegance,
light Mediterranean sophistication.
```

---

## 08｜风格 5：Iberian Sol Stamp（伊比利亚复古 / 西葡暖阳邮票）

### 风格定位
更偏暖色、陶土、石灰白墙、日照感。  
适合街景、建筑、山地、乡村、城镇、黄昏照片。

### STYLE MODULE

```text
STYLE NAME: Iberian Sol Stamp

Transform the source image into a vintage Iberian postage-stamp artwork inspired by Spain and Portugal.

AESTHETIC:
sun-baked,
earthy,
architectural,
warm,
vibrant but still aged and printed.

COLOR PALETTE:
white paper,
aged cream,
limewashed white,
dusty terracotta,
burnt sienna,
warm ochre,
olive,
deep teal,
sun-faded cobalt,
brick red,
shadowed umber.

GRAPHIC LANGUAGE:
graphic tonal grouping,
clear sunlight-shadow separation,
slightly bolder shapes,
poster-print clarity,
subtle print roughness,
restrained halftone.

POSTAL DETAILS:
perforated border,
slightly stronger corner denomination emblem,
faded postmark,
thin inner frame,
optional editorial travel title.

MOOD:
warm stone cities,
afternoon light,
old plazas,
Iberian nostalgia,
earthy collectible beauty.
```

---

## 09｜风格 6：British Heritage Stamp（英伦复古 / 传统收藏邮票）

### 风格定位
更克制、更传统、更档案型。  
适合建筑、人像、街景、风景等，整体更稳、更“收藏册”气质。

### STYLE MODULE

```text
STYLE NAME: British Heritage Stamp

Transform the source image into a refined British heritage-style vintage postage stamp.

AESTHETIC:
restrained,
classic,
traditional,
archival,
formal,
quietly elegant.

COLOR PALETTE:
white paper,
ivory,
warm gray,
deep burgundy,
forest green,
navy,
dusty blue,
muted brown,
stone beige,
soft charcoal.

GRAPHIC LANGUAGE:
precise printed structure,
conservative layout,
crisper engraved-print influence,
subtle line detail,
controlled color palette,
modest halftone and archival wear.

POSTAL DETAILS:
classic perforation,
clean margin,
formal inner frame,
traditional denomination area,
measured circular postmark,
discreet typographic hierarchy.

MOOD:
museum-like,
philatelic,
timeless,
understated prestige,
heritage collectibility.
```

---

## 10｜风格 7：Nordic Modern Archive Stamp（北欧极简复古邮票）

### 风格定位
如果你想保留“复古邮票”这个概念，但想让画面更干净、更极简、更现代主义一点，这套会很好用。

### STYLE MODULE

```text
STYLE NAME: Nordic Modern Archive Stamp

Transform the source image into a Nordic-inspired vintage-modern postage-stamp artwork.

AESTHETIC:
minimal,
clean,
graphic,
quiet,
modernist,
archival,
restrained.

COLOR PALETTE:
white paper,
cool ivory,
mist gray,
desaturated blue,
pine green,
muted rust,
stone beige,
soft charcoal,
dusty ochre.

GRAPHIC LANGUAGE:
strong simplification,
clean negative space,
minimal decoration,
modernist balance,
subtle print grain,
very restrained aging.

POSTAL DETAILS:
perforated edge,
very clean light paper base,
minimal inner frame,
small postmark,
very discreet denomination panel,
simple typography.

MOOD:
calm,
design-forward,
minimal,
collected,
premium,
quietly vintage.
```

---

## 11｜统一文字模块（可选）

如果你希望每张图都能挂上文字，可以使用这个共享模块。

```text
TYPOGRAPHY MODULE:
If text is enabled, use tasteful vintage travel-poster typography.
A large uppercase place name may appear near the top.
A smaller country or region line may appear below it in spaced uppercase letters.
A compact denomination panel may appear in one corner.
A small caption may appear near the lower area.
All text should feel physically printed into the paper, slightly aged, and integrated into the stamp design.
Do not let text dominate or cover the source image.
```

---

## 12｜无文字纯视觉模块（推荐备用）

如果模型容易生成乱码，先用这版更稳。

```text
NO-TEXT MODULE:
Do not add readable words, letters, dates, currencies, or logos.
Retain only the philatelic structure:
light paper base,
perforated edges,
inner frame,
subtle postmark,
paper grain,
halftone,
and archival aging.
```

---

## 13｜最推荐的默认组合

如果你希望有一个“稳定、通用、适合多数图片”的默认版本，我推荐：

### 通用默认组合 A（最稳）

```text
BASE: shared base system
STYLE: Napoli Archivio Stamp
TEXT: no-text module
AGING: medium
FIDELITY: maximum
PAPER BASE: warm white / ivory
```

### 通用默认组合 B（偏法式优雅）

```text
BASE: shared base system
STYLE: Paris Belle Époque Stamp
TEXT: optional
AGING: light to medium
FIDELITY: maximum
PAPER BASE: white / cream
```

### 通用默认组合 C（偏轻盈海岸）

```text
BASE: shared base system
STYLE: Côte d’Azur Retro Stamp
TEXT: no-text or light text
AGING: light
FIDELITY: maximum
PAPER BASE: clean white
```

---

## 14｜一段式万能 Prompt 模板（可直接复制）

> 使用方法：把 `[STYLE MODULE]` 替换为上面任意一套风格描述即可。

```text
Use the uploaded image as the authoritative composition and preserve its subject, identity, pose, camera angle, perspective, framing, crop logic, object count, silhouettes, architecture, landscape structure, skyline, vegetation, lighting direction, and important details as faithfully as possible. Do not redesign the scene and do not invent landmarks or decorative objects unless they already exist in the source image. Convert only the visual language into a refined vintage postage-stamp artwork. Present the result as a collectible philatelic print with classic perforated edges, a narrow paper margin, and a restrained inner printed frame. Use a clean white, warm white, ivory, or lightly aged cream paper base. The overall substrate must stay light, and must not become black, charcoal, or dark poster-style paper. Add elegant old-print characteristics with restraint: fine paper grain, subtle foxing, slight yellowing, tiny ink speckles, soft halftone, slight print misregistration, mild fading, minor handling marks, and softened printed edges. Keep the source image clearly recognizable, and allow only style conversion through recoloring, tonal simplification, vintage print rendering, paper aging, stamp-edge construction, and optional postal graphics or typography. A faded circular postmark and subtle cancellation lines may be added but must remain secondary. [STYLE MODULE] The final result should feel collectible, archival, elegant, and premium on a light paper base.
```

---


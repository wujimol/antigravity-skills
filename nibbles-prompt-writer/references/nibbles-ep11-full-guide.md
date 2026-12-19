# NIBBLEs EP11 提示词语法与多模型迁移教程

先给你一颗极其定心的丸子——Nibbles 在中、日、英三语环境下充分训练，单语混写来者不拒，无论你偏爱长自然语言、短自然语言、`Tag + NL` 混合、纯 Danbooru Tag，还是需要极其精细的局部权重（`[text::weight]`）与 BBox 空间粗定位（`[bbox:x1,y1,x2,y2]`），它全都能极其顺畅地一并接住。

它的文本编码器（TE）对传统纯 Tag、`Tag + NL`、长短句子以及你攒了半辈子的镜头、构图、画风词汇都有着极其敏锐的理解力，只是对不同词类和句式的脾气跟旧模型略有差异。所以大可不必把老手艺推倒重来，以往顺手的正文写法照常沿用即可，真正需要死守的核心规矩其实极其集中——无非是**开头约定模板**（媒介声明、`@artist` 空格格式、相互独立的画质与视觉复杂度；全局画师串前置后置任选）以及**正数方括号权重 `[text::weight]`**（官方网页编辑器及兼容前端里输入变色即生效；负面提示词日常留网页默认值就够，复杂构图再按需补 `0–1000` 的 `[bbox:...]` 粗定位）。EP11 同步打通了画风参考、角色参考、单/多图编辑、分区画师串与多模型迁移对照——顺嘴提醒一句，下文示例里的 `@artist1`、`@artist2` 全是格式占位符，千万别原样拷进去生图，到时候跑出个四不像还回头冲我哈气，那可就极其冤枉了。

---

## 一、整体结构与画幅选择

### 1. 一条标准提示词的推进顺序

Nibbles 消化长文本与空间层次的能力极其强悍。它不怕你写得长，最怕的反而是一堆发色、裙摆、背景灯牌东一爪西一爪搅成一锅糊涂粥。无论是两三句短速写，还是上千字精雕大构图，按下面这套极其清晰的五步顺序排好队，画面结构立马稳得不像话：

1. **开头约定段**：干脆利落地声明底层媒介（动漫插画或写实摄影）、画师风格（`@artist`，也可以留到全文末尾后置）、年份、画质档位与视觉复杂度。
2. **构图与机位**：交代景别（全身、七分身、半身、特写）、机位角度（平视、仰拍、俯拍、斜角）以及主体落在画布左中右哪块、占比几何。
3. **主体身份、外观与动作**：角色名连着所属作品一起绑死，把发色发型、瞳色神态、服装内外层次、手持道具与视线落点极其紧密地锁在同一段落内。
4. **前中远景与光影氛围**：按景深由近及远铺开——前景遮挡物、中景互动环境、远景天际或室内结构，再点破主光源方向、冷暖对比与空气质感。
5. **画内文字、BBox 局部定位或后置画师串（按需）**：要精确排版文字、给多人防串色或画多格漫画，在全局描述后追加文字载体说明或 `[bbox:...]` 局部框；习惯后置画师串的，正文收尾后另起一行落上整组 `@artist`。

段落之间建议空一行，读着极其清爽，改衣服改背景也方便精准动刀；碰到只认单行输入的界面，把换行删掉用空格或句号连起来，模型理解效果完全一致。

### 2. 常用画幅与构图匹配

动笔前先把宽高比例（宽 × 高）钉死——构图和画幅咬合上了，成图的气场会极其直接地立起来：

- **横图 `1536 × 896`（12:7）**：开阔风景、室内横展空间、双人或多人并排互动、电影宽银幕构图的本命画幅。
- **竖图 `896 × 1536`（7:12）**：单人站立全身、强调上下纵深的高塔与街巷、竖版海报封面、上下分格漫画。
- **方图 `1280 × 1280`（1:1）**：居中肖像、俯拍桌面静物、对称构图，或四周都需要保留呼吸空间的插画。

只要准备动用 BBox 坐标，务必先定死实际生成的分辨率，再按这张画布的宽高去规划每个框——先划框后换画幅，坐标全飘到天边去，可真让人极其头大。

---

## 二、开头约定项详解

开头一两句话管着整张图的渲染媒介、画风指向与细节密度，分量极其关键。有要求的项精准写出，没要求的项直接省略，干脆利落最讨喜。

### 1. 媒介与画风质感声明

- **标准二次元插画**：英文句首放 `anime illustration`（如 `An anime illustration by @artist1...` 或 `This anime illustration...`）；中文写 `一幅……动漫插画`。只想用最精简的默认起手，一句 `An anime illustration rated as best quality.` 就极其够用。
- **细分美术风格变体**：想要黑白漫画、复古赛璐璐、透明水彩或厚涂质感，直接在开头把渲染方式一锤定音：
  - 黑白线稿 / 漫画：`A vertical black-and-white manga illustration, rated as best quality...`
  - 复古年代赛璐璐：`This anime illustration, rendered in a 1990s retro cel-animation style with crisp black outlines and flat color fills...`
  - 三维渲染 / 绘本水彩：`一幅采用柔和透明水彩质感绘制的动漫插画，留有纸张肌理……`
- **写实摄影**：明确要生成真实照片时，千万管住手别留着 `anime illustration`！直接用摄影媒介起头，例如 `A candid color photograph`、`A direct-flash documentary photograph`、`Low, ground-level 35mm color photograph` 或 `一幅写实风格电影摄影作品`，随后老实铺开真实材质、自然光线与景深颗粒。

### 2. 画师标识（`@artistname`）与画师串位置

画师风格统一靠 `@` 前缀点名，**名称中间绝对不准留着下划线 `_`，统一改为空格**——每次看到有人顺手贴进 `@artist_114514`，真的让人极其想一爪拍掉：

- 错误写法：~~`@artist_114514`~~、~~`artist:artist_one`~~、~~`by artist_one`~~
- 正确写法：`@artist 114514`、`@artist1`、`by @artist one`

下面四条实战细节极其实用，吃透了画风稳一半：

1. **连接词与独立行写法**：自然语言里 `by @artist1`、`drawn by @artist1`、`created by @artist1`、`illustrated by @artist1` 全认，多画师用 `and` 或逗号连；要单调某位画师权重，写 `[@artist1::1.25]` 或 `[by @artist1::1.25]` 均生效。自己长期维护私有画师串的，把画师块**单独拆成一行置顶或置底**（如 `@artist1, [@artist2::0.8]`），与正文空一行隔开，轮换画风极其利索。
2. **带括号消歧后缀的画师名**：部分画师在 Danbooru 词表里拖着区分同名或社团的英文圆括号。在 Nibbles 里直接保留 `@`、空格和原括号，写作 `@artist1 (alias)` 即可，**完全不用**像早期 SD WebUI 那样加反斜杠折腾成 `\(alias\)`，也别手抖漏掉开头的 `@`。
3. **多画师混搭与权重配比（`[@artist::权重]`）**：
   - 甜点组合在 **2–6 位画师**之间：1–2 位定脸型与线条骨相，1–3 位补上色质感、光影或背景笔触。哈……真有不少人把十几个无权重画师一股脑平铺进去，结果互相打架抵消得极其彻底，最后喜提一张毫无特色的均值脸。
   - 在支持 `[text::weight]` 解析的官方编辑器或兼容前端中（输入后整段方括号自动变色即生效），用正数权重拉开主次极其痛快：
     - 主副分明配方：`drawn by [@artist1::1.35] and [@artist2::0.8] and [@artist3::0.55]`（主画师 `1.25–1.4` 稳住骨相线条，副画师 `0.7–0.9` 补色彩光影，第三位 `0.45–0.6` 仅借一点笔触肌理）。
     - 带消歧括号的画师加权：直接把原括号整块包进去，写作 `[@artist1 (alias)::1.25]`。
     - 双画师打包同权：`[@artist1, @artist2::1.3] and [@artist3::0.7]`。
   - 在不支持方括号权重解析的本地裸节点或不想加括号时，把核心主画师排第一位，或在句子里写 `created by @artist1 with primary emphasis, and @artist2` 划清主次。
4. **严防提示词「肘击」画师画风（画风保护与思考模式协同）**：
   - 这是一个极其隐蔽又极其致命的坑——当你已经挂了辨识度拉满的 `@artist` 画师串（尤其是平涂、概括线条、水彩或复古笔触），正文却忍不住堆砌一堆重度商业精修词（`volumetric dust motes`、`subsurface scattering`、`cinematic rim lighting`、`intricate fabric folds`、`hyper-detailed shading`），再硬塞 `impasto / cel shading` 或常驻 `high visual complexity`，正文修饰就会把画师原本的笔触极其粗暴地一肘撞飞，全给你拉成千篇一律的商业厚涂。
   - **想原汁原味护住画师手感，记住三条铁律**：① 常规画面省掉 `high visual complexity`；② 正文不写笔触与上色流派词，光线只交代客观几何方向（`backlighting`、`sunlight from upper left`、`diagonal shadow across the floor`），上色权全交给画师串；③ 前端**思考模式（Thinking Mode）务必关掉（`Off`）**，免得内置扩写自作主张往提示词里塞满厚涂滤镜词（思考模式只适合只输一句话模糊灵感、不挂特定画师串时的快速代写）。
   - 反过来，**不挂画师串**或明确想靠文字强控渲染流派时，再敞开了描写光影肌理与笔触质感。

#### （1）全局画师串前置与后置写法

全局画师串既能塞进开头约定段，也能拎到整段正文写完之后另起一行。写长自然语言、`Tag + NL` 或者高频切画师串测试时，**极其推荐试试后置写法**——先把人物、机位、动作和光影交代得明明白白，空一行，最后啪地落上整组画师。不少画师串挪到末尾后，脸型、勾线和上色表现反而极其贴近你想要的原味。

**写法 A：画师前置（写进开头约定段）**

```text
An anime illustration by [@artist1::1.25] and [@artist2::0.85], rated as best quality, year 2026.

A young woman with short black hair and amber eyes leans against the open window of a night train. She rests her chin on her left hand and looks out at the lights along the coast. Waist-up shot, side view. The warm reading lamp above her catches the rim of her glasses.
```

**写法 B：画师后置（正文收尾后另起一行）**

```text
An anime illustration rated as best quality, year 2026.

A young woman with short black hair and amber eyes leans against the open window of a night train. She rests her chin on her left hand and looks out at the lights along the coast. Waist-up shot, side view. The warm reading lamp above her catches the rim of her glasses.

Drawn by [@artist1::1.25] and [@artist2::0.85].
```

纯 Tag 写法直接把 `[@artist1::1.25], [@artist2::0.85]` 接到词串末尾；自然语言末尾也能写 `The image uses @artist1 and @artist2 as artist-style references.`

想搞清楚自己手里这组画师串前置香还是后置香，别凭感觉空想——**固定种子、画幅、正文与权重**，只把画师这一行从首行挪到末行，换几组种子仔细对比眼神、发丝、衣褶和阴影边缘，差别一目了然。**切记，同一组全局画师放一次就够了**；开头贴一遍、结尾再贴一遍，等于把画师词叠了双倍，画风过载不说，正文细节还容易被极其无情地挤掉。

#### （2）分区画师串的位置

整图统一画风用全局画师串；双人各挂各的画师、或者人物与背景拆成不同笔触时，直接撤掉全局画师串，把各自画师串紧跟在对应 `[bbox:...]` 框与对象后面，例如 `[bbox:0,0,480,1000] 左侧人物半身像，drawn by @artist1 and @artist2;`。双联、三联、双人共伞、同心圆和单人六区的完整成稿都在第五章第 6 节。

### 3. 年份标识

年份词锚定时代画风与涂抹习惯，直接写入开头约定段即可：

- 英文写法：`year 2025`、`in 2025`、`in year 2026`（也可并列写 `in year 2025 and year 2026`）
- 中文写法：`于 2025 年绘制`、`2026年`
- 常用规律：现代精致商业插画与细腻光影通常配 `2024`、`2025` 或 `2026`；刻意追求九十年代或千禧年怀旧动画质感，改配 `year 1995` 或 `in 2002`。没有年代需求直接省略。

### 4. 质量词与视觉复杂度

画质（Quality）与视觉复杂度（Visual Complexity）是两根完全独立的控制杆。**每个维度最多选一个词，放在开头，各写一次**；未指定的维度直接留空。

| 控制维度 | 英文标准用词 | 中文自然写法 | 画面作用 |
| --- | --- | --- | --- |
| 质量 · 最高档 | `best quality` | 最佳画质 | 线条干净、结构完整、光影与细节完成度最高（日常默认首选） |
| 质量 · 良好档 | `good quality` | 良好画质 | 完成度良好，笔触相对松弛自然 |
| 质量 · 较低档 | `low quality` | 较低画质 | 仅在刻意模拟粗糙草图或做对比测试时使用 |
| 质量 · 最低档 | `worst quality` | 最低画质 | 正面提示词一般不用 |
| 复杂度 · 高 | `high visual complexity` | 高视觉复杂度 / 画面视觉复杂度高（或较高） | 倾向生成丰富的前中远景层次、繁复服饰配件与密集环境元素 |
| 复杂度 · 低 | `low visual complexity` | 低视觉复杂度 / 画面视觉复杂度低 | 倾向干净留白、单色或极简几何背景，把注意力集中在单一主体上 |

**四种常用搭配策略**：

- **`best quality` + `high visual complexity`**：完整大插画、群像、繁华街景、杂物丰富的室内或特效密集画面。
- **`best quality` + `low visual complexity`**：角色设定立绘、纯白底人物、极简海报、Q 版贴纸或大留白构图——人物画工依旧极其精致，模型也不会手痒往纯白底里塞满莫名其妙的杂物。
- **只写 `best quality`（省略复杂度）**：由正文自行决定背景繁简，常规半身像或中等环境画面用着极其省心。
- **细节与复杂度的配合**：`high visual complexity` 只管整体元素密度倾向，不会替你凭空造物——想要丰富层次，正文仍要写实前景、中景、远景的具体物件与位置；想要极简留白，顺手写清 `against a plain white background` 才稳。

### 5. 角色名称、官方皮肤与同人换装写法

写既有二次元角色时，先看清当前走的是「自然语言句子」还是「Danbooru 词条块」，各自守好各自语法，千万别把两种语境拧成一团：

1. **两种语境的标准角色格式**：
   - **自然语言句中**：英文用 **`角色名称 from 所属作品`**（拼写顺序建议贴合 Danbooru 姓前名后的习惯，如 `Makise Kurisu from Steins;Gate`、`Urawa Hanako from Blue Archive`、`Aemeath from Wuthering Waves`、`SEKAI from the CeVIO / KAMITSUBAKI STUDIO series`）；中文用 **`《所属作品》中的角色名`**（如 `《碧蓝档案》中的阿洛娜`）。
   - **Danbooru Tag / 模块化词条行中**：使用去下划线的标准角色消歧词条 **`character (series)`**（或 `character, series`），人数照旧写 `1girl` / `2girls`（如 `1girl, amiya (arknights), long brown hair...` 或 `1girl, makise kurisu, steins;gate...`）。千万别在纯逗号词条行里混写成 `Amiya from Arknights, girl, ...` 这种半句半词条的怪格式。
2. **三种造型与换装场景**：
   - **官方默认原皮**：写出角色标识后，同步配齐当前景别可见的核心先天外貌（发色发型、瞳色、光环/兽耳）与原版标志服饰，双重锚定比单扔一个名字稳得极其明显。
   - **官方实装皮肤 / 异格造型**：Danbooru 已收录的官方皮肤，词条模式直接写去下划线的 **`character (costume) (series)`** 专名（例如 `kisaki (swimsuit) (blue archive)`、`sorasaki hina (dress) (blue archive)`、`degenbrecher (the shadow of the dark moon) (arknights)`）；自然语言模式写 `Character from Series wearing her official [皮肤名称] outfit`，并写出该皮肤具体衣着。
   - **自定义同人换装（私服 / 跨界穿搭）**：**角色名、所属作品名与先天特征（发色、瞳色、光环、兽耳、呆毛）绝不能删**——为了换衣服把角色名删了，画出来的可就是陌生路人！彻底清干净原版制服词，直接接新穿搭（怕压不住就用 `[新服装款式::1.25]` 正向提权）。若某角色的原版帽子、外套或武器伴生惯性极其顽固、换完装还反复冒出来，再把那件具体配件（如 `peaked cap`）单独补入 **`Negative Prompt`** 排除。
3. **景别裁切线纪律（防镜头被强行拉远）**：
   - 写头像（`portrait`）、半身像（`upper body`）或特写（`close-up`）时，**裁切线以下的裙摆、裤子、丝袜和鞋靴一概不写**。你嘴馋多写了一双皮鞋，模型为了把鞋画进画框，分分钟把镜头倒退三米拉成全身图——到时候可别冲着画布哈气。

### 6. 避免仅写极简泛化标签

Nibbles 压根不是拿「只有 `1girl, solo` 或 `a picture of a girl` 寥寥几个词」作为主训练格式的。提示词短得抠抠搜搜、缺少画面锚点时，人体结构、线条精致度和背景完成度会极其明显地往下掉。注意：`1girl, solo` 本身并非禁用词（在完整纯 Tag 或模块化词条头里照常保留），真正需要避开的是**只甩几个极短标签而不补齐正文细节**。单人画面也请写全「开头约定 + 发型发色与表情 + 服装款式 + 景别动作 + 背景与光线」。

---

## 三、五种写法与完整示例

### 1. 纯自然语言（NL）

只要涉及遮挡关系、视线拉扯、多层次景深、材质反光和细腻情绪氛围，纯自然语言的表现就极其惊艳。

#### 自然语言提示词的五步展开

构思画面（例如「白发少女在雨夜车站等车」）时，按下面五步顺次展开，节奏极其舒服：

1. **定开头（画师串前置后置任选）**：媒介 + 年份 + 画质与复杂度；前置画师直接嵌首句，后置则留到第五步结束后另起一行。  
   *例*：`一幅由 [@artist1::1.35] 和 [@artist2::0.8] 于 2025 年绘制的、被评为最佳画质的动漫插画，画面视觉复杂度高。`
2. **定机位与景别**：定好镜头远近、机位高低与人物站位。  
   *例*：`画面采用 16:9 横幅平视偏低机位的七分身构图，主体位于画面右侧三分线附近，左侧留出向远方延伸的潮湿铁轨与站台空间。`
3. **定人物外观与动作细节（关键特征顺手套 `[短语::权重]`）**：发色发型 → 瞳色神态 → 服装外内层次 → 双手动作；最怕模型偷懒漏画的核心道具或质感，直接用方括号加权嵌在句子里。  
   *例*：`一位留着及腰银白色长直发、额前有轻薄齐刘海的少女安静站在站台黄线内侧，淡蓝色眼眸微垂望向铁轨远方。她身穿深灰色宽松长款风衣，内搭白色高领毛衣与深蓝百褶裙，颈间围着浅格纹羊绒围巾；右手撑着一把[凝结着细密水珠的透明长柄雨伞::1.25]，左手插在风衣口袋里。`
4. **定前中远景环境**：前景放一两个拉出纵深的小元素，中景交代人物脚边身侧，远景交代天空或建筑消隐关系。  
   *例*：`前景左下方掠过几缕失焦的斜雨丝与铁轨碎石；中景是反光的湿滑水泥站台、长椅与立式旧站牌；远景墨蓝色夜空下，远处列车车头的一点暖白色探照灯光正穿透雨雾驶来。`
5. **定主光、色调与画面收束**：写明最亮的光打哪儿来、冷暖如何交织（别在正面嘴碎提“无文字/无水印”，默认负面自己管着，真冒出来再单补负向词）。走后置画师路线的，本段收尾后另起一行贴入画师串。  
   *例*：`站台顶棚下的冷白色荧光灯从上方打亮透明雨伞与少女肩头，与远处驶来列车的[暖金色雾中光晕::1.2]形成冷暖交织的湿润散景，暗部层次清透，画面边缘自然收束在雨夜暗影里。`

五步一气连起来，就是一条骨架极其严密、主次极其分明的成稿提示词。句子内部随时可以穿插 `[局部短语::数值]` 微调重点，只要官方编辑器里该段自动变色，就代表它稳稳吃进去了。

#### 示例 1A：英文单人极简背景立绘（高画质 + 低复杂度 + 局部短语加权）

```text
An anime illustration rated as best quality, with low visual complexity, drawn by [@artist1::1.3] and [@artist2::0.7] in 2026, shows Aemeath from Wuthering Waves standing in a full-body three-quarter view against a clean, pure white background.

Her long pink hair is tied into a [high, bouncy ponytail accented with four-pointed star sparkles::1.2], with soft bangs framing her forehead. Turning slightly toward the camera with a bright grin, she raises one hand beside her cheek in a V sign while carrying a pale pastel surfboard decorated with pink star motifs behind her back.

She wears a light blue-and-white sporty two-piece swimsuit layered under an [unzipped white hooded cropped jacket slipped off both shoulders::1.15], paired with thin dark thigh straps and flat white ankle-strap sandals. Even, soft studio daylight with [crisp clean linework::1.2], smooth cel-shaded color transitions, and generous white negative space around the silhouette.
```

#### 示例 1B：英文双人前后景擦肩叙事（高复杂度 + 空间隔离）

纯自然语言写多人同框，关键在于极其严格地给每人钉死方位（左前景 / 右中景）与屏幕占比，把各自衣着与动作锁死在各自段落里，再交代两人之间的干净留白间隙：

```text
An anime illustration by @artist1 and @artist2, rated as best quality with high visual complexity, in year 2025. A 16:9 wide-angle key visual depicts two travelers passing each other in opposite directions on a rain-washed stone overpass at twilight, exchanging a brief sideways glance.

In the left foreground, a young woman in a hip-up crop walks toward the lower left, her near shoulder slightly clipped by the left frame edge. She turns her head back to the right to meet the other traveler's gaze while tucking a windblown lock of reddish-brown hair behind her ear. She has violet-blue eyes and wears a crisp white shirt with rolled sleeves, a loosened crimson tie, an open camel trench coat, dark shorts, and opaque black tights.

Right of center, further up the sloped bridge ramp, a tall young man appears roughly one-third her screen height in three-quarter rear view as he walks away toward the upper right. One hand rests in his trouser pocket while he glances back over his shoulder. His unbuttoned white coat catches the crosswind over a charcoal shirt, leaving a clean, unobstructed gap of wet stone and misty air between their two silhouettes.

Beyond the iron bridge railings, layered city rooftops, railway arches, and distant signal lights fade into cool teal-blue evening haze. Shallow puddles across the dark slate pavement mirror the pale ivory sky and faint amber streetlamps, with crisp wet specular highlights and subtle film grain.
```

#### 示例 1C：中文模块化分段写法（句内穿插权重强化造型与光影）

中文除了常规散文分段，还可以直接拿 `人物主体：`、`服饰与道具：`、`背景与光影：` 切出极其规整的结构块，句中随时给核心穿搭、眼神或光效套上 `[中文短语::权重]`：

```text
一幅由 [@artist1::1.4] and [@artist2::0.85] 于 2025 年绘制的、被评为最佳画质的动漫插画，画面视觉复杂度较高。[高对比霓虹暗调美学::1.25]，整体采用紧凑的半身斜构图，呈现街头夜色下的主视觉肖像。

人物主体：一位黑发红瞳的少女微侧身站在画面中央偏左，梳着[细红绳编织的双麻花辫::1.2]，齐刘海一侧别着银色十字发卡。她略微仰起下巴直视镜头，[微发光的冷冽绯红双眸::1.25]清晰锐利，嘴角带着一丝克制的浅笑。

服饰与道具：身穿[深黑色立领改良中式无袖上衣::1.25]，领口带有暗金色盘扣与细巧刺绣，外披一件[滑落至手肘的亮红色宽松飞行员夹克::1.2]，双手戴黑色露指皮手套，右手自然垂在身侧握着一副深色金属框耳机。

背景与光影：背景是雨夜暗巷里斑驳的深色砖墙与失焦的远景霓虹灯牌。[强烈的青蓝色侧逆光与暖红色背光::1.3]分别从左右两侧勾勒出少女发丝、夹克褶皱与肩部轮廓，硬光与深邃暗部交织出鲜明的立体层次。
```

#### 示例 1D：日语及中日英混写（同样支持 `[短语::权重]`）

Nibbles 原生吃透三语及混写，方括号权重直接套在日文词组上照样极其灵光：

```text
[@artist1::1.3] と [@artist2::0.8] によって 2025 年に描かれた最高画質（best quality）のアニメイラスト、high visual complexity。

夕暮れの古い図書室の窓辺に佇む黒髪ロングヘアの少女を、ややローアングルのミディアムショットで捉えている。彼女は濃紺のセーラー服に白いスカーフを身につけ、開いた古い洋書を両手で胸元に抱えながら、窓の外に広がる茜色の空と[舞い散る桜の花びら::1.2]を静かに見つめている。[斜めに差し込む琥珀色の西日::1.25]が、舞う埃と彼女の長い睫毛、髪の輪郭を柔らかく照らし出している。
```

#### 示例 1E：写实摄影写法

```text
A direct-flash documentary color photograph of a late-night convenience store storefront after a summer downpour. Viewed from across the wet two-lane street at eye level, warm fluorescent interior light spills through the wide glass windows onto glistening asphalt and striped pedestrian crosswalk paint.

Near the sliding glass entrance on the left, a silver bicycle leans against a metal guardrail beside stacked blue plastic crates. Crisp reflections of red and green traffic signals stretch across shallow rainwater puddles in the foreground, with natural 35mm lens falloff, realistic surface wear, and fine color grain.
```

---

### 2. `Tag + NL` 混合写法（三种常用结构）

手里已经攒了一套顺手画师串、镜头标签或角色外观词的创作者，用 `Tag + NL` 会觉得极其顺滑——前半段 Tag 稳准狠定零件，后半段自然语言精细抓动作构图，两头都能套 `[文本::权重]`，全局画师串前置后置随心切。实战里最顺手的三种结构如下：

#### 结构 A：开头「加权画师串 + 光影镜头 Tag」+ 正文「全自然语言」

适合由文本主动把控渲染氛围的场景，画师配比和光影质感放开头，人物与场景交给自然语言：

```text
anime illustration, best quality, high visual complexity, year 2026, [@artist1::1.35], [@artist2::0.85], [@artist3::0.55], [watercolor texture::0.6], bloom, soft bokeh, shallow depth of field, [cinematic warm sidelight::1.25], crisp lineart.

A girl with long silver hair braided loosely over one shoulder sits at an outdoor wooden cafe table under a striped canvas awning. She wears a pale olive knit vest over a white collared shirt and stirs a [tall glass of iced lemon tea::1.15] with a long metal spoon, looking up toward the viewer with calm emerald eyes. [Dappled morning sunlight::1.2] filters through overhead tree leaves onto the tabletop and her sleeves.
```

#### 结构 B：前段「角色外观 Tag 词表」+ 空行 + 后段「完整自然语言构图」

还原既有二次元角色时，第一段用去下划线的标准词列出外貌与服装零件（易漏配饰加 `[tag::1.2]`），空一行再由自然语言统筹机位、动作与光影：

```text
This anime illustration, drawn by [@artist1::1.3] and [@artist2::0.8], best quality, year 2025, 1girl, solo, [long twintails::1.2], aqua hair, [red hair ribbons::1.2], golden eyes, white sailor collar, sleeveless blouse, pleated dark skirt, thighhighs, [holding acoustic guitar::1.25],

Viewed from a slightly low three-quarter angle on a sunny school rooftop, the aqua-haired girl leans back against the chain-link perimeter fence while cradling a wooden acoustic guitar across her lap. Her long twintails catch the brisk midday breeze against a deep cobalt sky stacked with [towering bright white cumulus clouds::1.2], crisp hard sunlight casting diamond-patterned fence shadows across the concrete floor.
```

#### 结构 C：模块化特征解耦写法（独立画师行 + 外貌/服装分行 + 零复读克制动作段）

高频换画师、换角色、换衣橱时，这套物理拆行结构用起来极其优雅，还顺带剔除了重度光影滤镜词免得肘击画师原有画风：

- **独立画师块（顶行或底行）**：单占一行放去下划线的 `@artist` 串，想换画风整行替换，想试后置整行拖到底。
- **全局词条头**：`anime illustration, best quality` + 人数 + 景别视角 + 场景与客观光线方向（常规省略 `high visual complexity`）。
- **人物特征双行分离**：第 1 行写「Danbooru 角色词条 `character (series)` + 先天外貌 + 表情视线」；第 2 行只写「当前景别裁切线内可见的服装与配饰」。
- **克制空间动作段**：自然语言只用 `she / he`（双人用 `On the left` / `the girl on the right`）写站位、重心、手部交互与环境几何，**绝不把上面写过的发色和常规衣服啰嗦复读一遍**——以后改图换装只需替换第 2 行服装词条，下方动作句一个字都不用动。

**单人解耦范式**：

```text
@artist1, [@artist2::0.8]

anime illustration, best quality, 1girl, solo, [cowboy shot::1.15], [dutch angle::1.2], from below, indoors, industrial corridor, overhead pipes, red warning light, steam, backlighting.

amiya (arknights), long brown hair, [upright rabbit ears::1.2], blue eyes, serious expression, furrowed brows, looking back, looking at viewer.
black jacket, open coat, rhodes island uniform, white collared shirt, dark ribbon, fingerless gloves, black pleated skirt.

Standing in the right foreground with her torso angled away, she turns her head sharply over her left shoulder toward the camera while pressing her right palm flat against a steel bulkhead, her left arm hanging tense at her side. Heavy pipes and red warning lamps recede along the left perspective wall into drifting white steam, casting diagonal shadows across the metal grating floor.
```

**双人左右分块解耦范式（留心：`upper body` 半身景别极其克制地不写腰线以下的裙裤鞋袜）**：

```text
@artist1, [@artist2::0.75]

anime illustration, best quality, 2girls, upper body, eye level, indoors, greenhouse, wooden workbench, potted plants, daylight.

Two girls stand facing each other across a narrow wooden workbench inside a glass greenhouse, passing a small terracotta seedling pot from left to right.

On the left: 1girl, short black hair, bob cut, brown eyes, gentle smile, looking at another.
ochre apron, white collared shirt, rolled-up sleeves.
Standing in the left near foreground facing half-right, she cradles the base of the terracotta pot with both hands and extends it forward across the bench toward the girl on the right.

On the right: 1girl, long brown hair, single braid, hair over shoulder, green eyes, parted lips.
unbuttoned blue cardigan, knitwear, white camisole.
Standing on the right slightly farther back and angled left, she reaches out with both open hands to receive the pot while keeping her gaze fixed on the transfer.

Trays of young green sprouts sit on the wooden tabletop in the lower-left foreground, with glass panes and metal plant racks receding into the background under daylight entering from the upper left.
```

---

### 3. 纯 Danbooru Tag 格式

习惯全程逗号标签串也完全没问题，按下面五条规范收拾一下，Nibbles 照样吃得极其顺畅：

1. **下划线全部改空格**：`long_hair` 改 `long hair`，`looking_at_viewer` 改 `looking at viewer`。
2. **标准开头与画师位置**：固定用 `anime illustration, best quality`（按需加 `high / low visual complexity`）和 `year 2026` 起手；画师串紧跟年份之后，或者整组放到全串末尾均可。
3. **权重统一改 `[tag::weight]`**：彻底戒掉圆括号 `(tag:1.3)` 和花括号套娃 `{{{tag}}}`，统一写作 `[@artist1::1.35]`、`[warm rim lighting::1.25]`，关联标签也能打包成 `[windblown hair, floating scarf::1.2]`，确认官方编辑器变色即生效。
4. **旧标签照常理解，别留旧质量咒语**：原有的外观、动作、镜头 Tag 照常保留；像 `score_9`、`masterpiece, ultra-detailed, 8k` 这类针对旧模型特调的质量咒语在 Nibbles 上响应早已不同，直接交给 Nibbles 标准质量与复杂度词接管更稳，个别响应偏弱或偏强的词用 `[tag::weight]` 微调即可。
5. **按视觉层级排布完整要素**：开头约定（含前置画师串）→ 人数与角色作品 → 发型五官表情 → 服装鞋袜配饰 → 肢体动作与朝向 → 场景天气 → 景别机位与加权光线（→ 后置画师串），把画面锚点喂足。

```text
anime illustration, best quality, high visual complexity, year 2025, [@artist1::1.35], [@artist2::0.85], [@artist3::0.55], 1girl, solo, makise kurisu, steins;gate, long chestnut hair, blunt bangs, violet eyes, slight smile, [looking back over shoulder::1.2], white collared shirt, [loosened red necktie::1.15], open beige jacket, black shorts, belt, black pantyhose, standing on pedestrian overpass, hand on railing, [windblown hair::1.2], sunset, orange and purple clouds, city skyline, railway tracks below, [warm golden rim lighting::1.25], cowboy shot, from behind, shallow depth of field
```

---

### 4. 权重条件（`[text::weight]`）与负面提示词详解

想微调多位画师的画风占比、把爱偷懒漏画的配饰拎出来，或者让抢戏的元素乖乖退后半步，在官方网页编辑器及兼容前端中直接用方括号局部权重就行。

#### （1）标准语法、前端生效边界与负权重说明

把需要调权的内容塞进**英文半角方括号 `[]`**，中间用**两个英文半角冒号 `::`** 连接正数权重值：

```text
[目标文本::权重数值]
```

- **编辑器变色即生效**：在官方编辑器里，**只要 `[text::weight]` 格式正确，整段方括号文字会自动变色**——极其直观。若是在未适配该解析器的第三方本地裸节点上跑（敲完纹丝不变色），方括号会被当成普通字面符号读进去，此时直接去掉方括号，改用词序与自然语言强弱控主次。
- **降权与排除别混为一谈**：形如 `[hat::-0.8]` 的**方括号负权重语法合法，但当前版本暂不起效**。保留某元素仅降低存在感用 `0.4 – 0.9`（如 `[steam::0.6]`）；想彻底剥离它，先从正面删净，仍反复冒头再单补入 **`Negative Prompt`（负面提示词框）**。
- **没变色就查这四处**：
  1. 误输成了中文全角括号 `【】` 或中文冒号 `：：`；
  2. 只写了一个冒号（`[text:1.3]` 不认，必须是双冒号 `::`）；
  3. 肌肉记忆敲成了传统 SD 圆括号 `(text:1.3)`；
  4. 方括号内部不小心套进了未闭合的另一层方括号。

#### （2）四类常见加权对象与稀疏点穴原则

权重块既可单列在首尾，也能**直接嵌进中英文自然语言句子的任意成分上**（冒号与数字间有无空格均可）。使用上务必坚持**极其克制的稀疏点穴**——整条提示词只挑 0–5 处真正决定画风配比、极端视角（`[from below::1.25]`、`[fisheye::1.35]`）或易漏特征点一下就够；给满屏普通衣服和长句全都套括号，等于通篇在扯嗓子喊重点，反而把画面拉崩。

- **单画师比例调配**：
  `An anime illustration drawn by [@artist1::1.4] and [@artist2::0.8] and [@artist3::0.55], ...`（`[by @artist1::1.4]` 同效）
- **多画师打包同步加权**：
  `drawn by [@artist1, @artist2::1.3] and @artist3`
- **句子内部局部名词 / 服装 / 视角加权**：
  - 英文：`a [young girl:: 1.3] wearing a [translucent organza cape::1.25] stands in the snow`
  - 中文：`少女梳着[红绳缠绕的双麻花辫::1.2]，身穿[暗黑系新中式立领外套::1.3]，眼神冷冽地直视镜头`
- **整体画风肌理或氛围微掺**：
  `[watercolor paper texture::0.6]`、`[动态感::1.35]`、`[电影级逆光与丁达尔光束::1.25]`

#### （3）正数权重数值阶梯参考（上限建议压在 `2.5` 以内）

| 数值区间 | 作用强度 | 典型用途 |
| --- | --- | --- |
| `0.40 – 0.75` | 轻度点缀 / 弱化 | 只借副画师一点上色肌理（如 `[@artist2::0.6]`），或轻掺材质质感（如 `[game cg style::0.5]`）而不喧宾夺主 |
| `0.80 – 0.95` | 温和收敛 | 某位画师或某个元素默认略抢戏时，微调退后半步 |
| `1.0` | 默认基准 | 直接写原文本，无需套方括号 |
| `1.10 – 1.35` | 主力强化区间 | 最常用、最稳妥的黄金档位，适合主画师、特殊视角、核心服装材质与易漏特征 |
| `1.40 – 1.80` | 强主导 | 强制扭转画风主导权，或死保极易被复杂构图吞没的极端透视与特殊元素 |
| `> 1.80`（上限 `2.5`） | 过载高危区 | 数值超过 `2.0–2.5` 极其容易引发潜在空间过饱和烤焦、线条焦糊或结构畸变，常规别碰 |

#### （4）常见权重与排斥写法辨析

| 写法 | 示例 | 在 Nibbles 中的表现 |
| --- | --- | --- |
| **Nibbles 正数方括号** | `[@artist1::1.3]`、`[飘扬的长发::1.2]` | **官方编辑器/兼容前端支持**，自动变色高亮；未适配本地节点请省略方括号 |
| **方括号负权重** | `[hat::-0.8]` | 合法预留语法，当前版本暂未生效；弱化保留用 `[hat::0.6]`，彻底排斥请进独立负面框 |
| **传统 SD 圆括号** | `(@artist1:1.3)`、`(((long hair)))` | 旧平台遗留习惯，在官方编辑器中不触发变色解析，建议改为 `[text::1.3]` |
| **NAI 数值前置 / 花括号** | `1.3::@artist1::`、`{{{long hair}}}` | **非原生格式**，硬粘进去极其容易打乱语句切分，迁移时务必改写 |

#### （5）负面提示词（`Negative Prompt`）的使用原则

**日常生图沿用官方网页默认的负面提示词就极其够用了。** 从 NAI、光辉系或 SDXL 搬家过来时，真没必要把旧平台常驻的几十个低画质、坏手、多指、多肢体词条成吨搬过来——先只调正向提示词，画面反而舒展自然。

写到手部动作、多人贴近与物体遮挡时，在负面框里疯狂念叨 `bad hands, extra fingers`，模型照样不知道到底谁抓着伞柄；正面把双手的物理落点交代得极其清楚，手部结构立马老实下来：

```text
The man on the left holds the umbrella handle in his right hand. The woman on the right lightly pinches the cuff of his left sleeve with two fingers. Both stand under the same transparent umbrella.
```

只有实测出图真的出现明确干扰项时，再精准增减对应的那一个词：

| 出图情况 | 正向提示词策略 | 负面提示词策略 |
| --- | --- | --- |
| 常规单人立绘、场景插画 | 完整写清人物、构图与光向 | **保持默认值不动** |
| 换装后原版帽子或配件死活不肯走 | 删净原版配件描述，写清新发型或新穿搭 | 单独补入 `peaked cap` 等具体配件词 |
| 画面角落反复长出画师签名或水印 | 写清角落是干净背景与留白（正面不提签名） | 单独补入 `signature` 或 `watermark` |
| 海报或招牌要出字但文字始终被压掉 | 标明文字载体与引号原文，如 `a sign reading "OPEN"` | 检查负面栏，**若有 `text` 务必删去** |

改动负面栏务必极其克制，只动跟当前问题直接挂钩的词——比如海报既要留英文标题又要清右下角野生签名，只补 `signature` 就行，手滑顺带塞进 `text`，标题立马跟着一起蒸发。

---

### 5. BBox 空间粗定位

画面一旦跨入双人/多人防串色、复杂前后景、多格漫画或精准排版标题气泡，直接请出 `0–1000` 归一化 BBox 划地盘，控场能力会极其显著地跃升。

提前摸准它的脾气：BBox 负责大体空间引导，不是像素级死裁切。整体方位和人物地盘跟得极其稳，但框的边缘、细微姿态和文字落点仍带一点自然漂移——所以全局段和框内照旧保留「画面左侧」「右上角」等方位词与接触关系，双管齐下最稳当。

#### （1）坐标系与语法规则

语法格式固定为：

```text
[bbox:x1,y1,x2,y2] 该框内的局部画面描述;
```

- **统一画布坐标**：无论横图、竖图还是方图，整张画布左上角为 `(0, 0)`，右下角为 `(1000, 1000)`；水平向右增大 `x`，垂直向下增大 `y`。
- **四个数字含义**：依次为 **`[左边界 x1, 上边界 y1, 右边界 x2, 下边界 y2]`**，`0` 到 `1000` 整数，满足 `x1 < x2`、`y1 < y2`。
- **尾部符号**：每段局部描述末尾加英文分号 `;`，一框一段看着极其省眼。

#### （2）常用画布分区坐标参考

`0–1000` 就是画布宽高的千分比（`250` = `25%`，`500` = 正中，`800` = `80%`）。常规构图懒得心算，直接从下表套用即可：

| 常见构图分区需求 | 可直接套用的 `[bbox:x1,y1,x2,y2]` | 空间位置说明 |
| --- | --- | --- |
| **全屏背景 / 整体氛围层** | `[bbox:0,0,1000,1000]` | 铺满整张画布 |
| **上半部远景天空 / 窗外景** | `[bbox:0,0,1000,620]` | 占画面上方约六成高度 |
| **下半部地面 / 桌面 / 水面** | `[bbox:0,550,1000,1000]` | 占画面下方约四成半（与远景适度重叠衔接） |
| **双人并排 · 左侧角色** | `[bbox:60,140,470,980]` | 左半屏七分身/全身，头顶与左边缘留出自然呼吸余量 |
| **双人并排 · 右侧角色** | `[bbox:530,140,940,980]` | 右半屏对称站位，中间 `470–530` 留出两人间距 |
| **近大远小 · 左前景大人物** | `[bbox:0,120,520,1000]` | 贴左边缘的近景半身/七分身大主体 |
| **近大远小 · 右中远景小人物** | `[bbox:620,340,860,880]` | 右侧偏远处的较小全身/七分身人物 |
| **顶部居中海报主标题** | `[bbox:150,40,850,170]` | 顶部留边 4%、左右各留 15% 的横排标题带 |
| **底部通栏字幕 / 副标题栏** | `[bbox:40,840,960,960]` | 底部通栏文字区 |
| **左侧角色头顶偏右对白气泡** | `[bbox:320,70,520,230]` | 适合竖排或短横排台词气泡 |
| **竖版上下两格漫画（含格沟）** | 上格 `[bbox:40,35,960,480]`<br>下格 `[bbox:40,520,960,965]` | 四周留白框边，中间 `480–520`（4% 高度）留作白色格沟 |
| **田字四格分镜（含十字格沟）** | 左上 `[bbox:40,35,480,480]` / 右上 `[bbox:520,35,960,480]`<br>左下 `[bbox:40,520,480,965]` / 右下 `[bbox:520,520,960,965]` | 横竖中央各留 `480–520` 作为分镜间隔 |

#### （3）有构图草图时的像素换算公式

在构图草图（分辨率 `width × height`）上量出像素框 `[px1, py1, px2, py2]` 时，宽高分别独立换算：

- **像素转 `0–1000` 坐标**：
  `x1 = round(1000 * px1 / width)`，`y1 = round(1000 * py1 / height)`（`x2`、`y2` 同理）
- **`0–1000` 反算像素位置**：
  `px1 = round(x1 * width / 1000)`，`py1 = round(y1 * height / 1000)`
- **换画幅铁律**：竖版草图改成横图生成，切勿照抄原竖图的归一化数字，必须先按横图构图重新安排左右位置再定框。

#### （4）书写顺序技巧：由远及近按景深叠框

BBox 框与框之间**允许合理重叠**。最稳的顺序就像画家一层层铺画布：**全局说明段 → 远景大框 → 中景建筑/家具框 → 主体人物框 → 手持物局部框或最上层的文字气泡框**。

#### 示例 5A：景深三层叠框（远景城市 + 中景天台铁丝网 + 主体少女，可与权重混用）

`[bbox:x1,y1,x2,y2]` 与 `[文本::权重]` 可以极其自然地同台协作（各自独立闭合方括号即可，千万别互相套进同一个方括号里）：

```text
一幅由 [@artist1::1.35] and [@artist2::0.8] 于 2025 年绘制的、被评为最佳画质的动漫插画，画面视觉复杂度高，采用 16:9 横幅前景透视构图与[黄昏紫金暮色光影::1.25]。在教学楼顶层天台边缘，菱形铁丝防护网外铺展着初亮灯火的城市远景，与网内背靠铁丝网小憩的高中少女构成安静开阔的傍晚氛围。

[bbox:0,0,1000,720] 透过天台防护网望出去的城市暮色全景远景，高空深靛青色向下过渡为天际线处的茜红余晖，灰蓝色城市建筑群间点亮了[细碎密集的橘黄街灯与远方道路散景::1.2];

[bbox:0,100,1000,1000] 斜向横贯天台边缘的镀锌菱形铁丝防护网与浅灰水泥地面中景，纤细的金属网格边缘反射着天边淡铜金色的晚霞，地面留有一小片倒映天空色彩的浅积水痕;

[bbox:460,80,850,1000] 背靠在画面右侧铁丝防护网上的黑长发少女七分身主体，身体放松微倚网面；深藏青色冬季校服西装外套敞开，露出白衬衫与松开的条纹领带，单侧戴有线耳机；她双手在胸前捧着[一罐温热的铁罐装奶茶::1.15]，微仰起脸望向远方亮灯的天际线，蓝灰色眼眸映着细碎灯火;
```

#### 示例 5B：双人特征隔离防串色 + 对白气泡指向

双人同框最让人炸毛的就是 A 的蓝头发串到 B 头上、两人的围巾外套胡乱混穿。用两个互不重叠的 BBox 框把两人隔开，**左框绝不提右框角色的颜色词，右框也绝不提左框角色的颜色词**，防串色效果极其立竿见影：

```text
An anime illustration by @artist1 and @artist2, rated as best quality with high visual complexity, in year 2025. A 16:9 indoor medium shot shows two girls sitting across from each other at a sunlit wooden cafe booth beside a rain-streaked window, chatting over dessert.

[bbox:0,0,1000,640] Warm timber cafe interior wall and a broad glass window looking out onto blurred autumn trees and soft golden afternoon bokeh;

[bbox:60,170,455,980] Seated on the left side facing right, a short-haired girl with sky-blue bobbed hair, a white beret, and amber eyes wears a cream cable-knit turtleneck sweater, holding a white ceramic mug with both hands and smiling warmly;

[bbox:545,155,940,980] Seated on the right side facing left, a girl with long straight jet-black hair, blunt bangs, and green eyes wears a burgundy wool scarf over a dark charcoal coat, resting her chin on her right palm while listening intently;

[bbox:365,660,635,940] On the dark walnut tabletop between them sits a porcelain plate with a strawberry shortcake slice, two silver forks, and an open sketchbook;

[bbox:290,75,495,215] A clean white oval speech bubble floating to the upper right of the blue-haired girl's head, with its pointed tail aimed toward the blue-haired girl's mouth, containing neat dark horizontal text reading "Try this cake!";
```

#### 示例 5C：竖版上下分格漫画（留格沟 + 跨格角色一致性）

画多格漫画，除了把格沟（gutter）留干净，**同一个角色跨越分镜再次出场时，务必在新框里重复她最具辨识度的 2–3 个外观锚点（如发色发型 + 眼镜 + 校服）**——不然上下两格直接给你换主演，看着可就极其出戏了：

```text
一幅由 @artist1 于 2026 年绘制的、被评为最佳画质的竖版彩色双格漫画插画（画幅 896 × 1536），画面视觉复杂度高。纯白纸张底色上上下排列两个带清晰黑色描边边框的横向漫画分镜，两格之间留有干净的水平白色格沟，阅读顺序为从上到下。

[bbox:45,35,955,475] 第一格（上方分镜）：清晨阳光明媚的玄关室内近景，梳着浅亚麻色单侧麻花辫、戴圆框眼镜、穿深绿格纹西装校服的少女正慌张地低头看手腕上的银色手表，嘴里叼着半片烤吐司，背景是半开的木门与鞋柜；分镜左上角有一个锯齿状白底黑边惊叹气泡，尾巴指向少女，框内竖排黑色粗体日文写着「遅刻しちゃう！」;

[bbox:45,525,955,965] 第二格（下方分镜）：室外樱花飞舞的坡道街道广角中景，同一位浅亚麻色单侧麻花辫、戴圆框眼镜、穿深绿格纹西装校服的少女单手按着书包带全力向画面右侧奔跑，发辫与裙摆随速度线向后飞扬，路边一只橘猫蹲在矮墙上歪头目送她跑过;
```

#### （5）另一种社区常见形式：开头约定段 + JSON 结构化布局（两种坐标制式示例）

除原生行内 `[bbox:x1,y1,x2,y2] 局部描述;` 外，社区中也流行「**开头一句 Nibbles 画质与画师声明 + 结构化 JSON**」（源自 MOSS-Image 空间布局模板，Nibbles 的 TE 对其中的语义与色板同样吃得极其顺畅）。以同一张 `1536 × 1024` 横图为例，有两种常见结构：

##### 示例 5D-1：JSON 结构一（`abs_centralized` + `yxyx` 中心原点坐标）

以画面正中心为 `(0, 0)`，半宽 `768`、半高 `512`，数组顺序为 **`[上 y1, 左 x1, 下 y2, 右 x2]`**（负值在左上，正值在右下）：

```text
一幅由 [@artist1::1.35] and [@artist2::0.8] 于 2025 年绘制的、被评为最佳画质的动漫插画，画面视觉复杂度较高。
{
  "summary": {
    "canvas": "single",
    "caption": "Wide graphic anime illustration of two girls standing back-to-back under a neon-lit railway bridge at night, crisp linework and cool cyan-magenta contrast."
  },
  "items": [
    {
      "label": "character",
      "bbox": [-348, -676, 492, -61],
      "palette": ["#E8EEF5", "#243048", "#3AA6FF"],
      "caption": "Left girl with long silver hair in a dark navy high-collared coat, holding a glowing cyan baton at her side and glancing left."
    },
    {
      "label": "character",
      "bbox": [-328, 62, 492, 676],
      "palette": ["#1E1E26", "#D9385A", "#F2D8DF"],
      "caption": "Right girl with short crimson hair and black headphones around her neck, wearing a cropped dark jacket and looking back toward the viewer."
    },
    {
      "label": "text",
      "bbox": [-471, -307, -358, 307],
      "text": "MIDNIGHT LINE",
      "caption": "Clean bold white sans-serif title centered near the top edge with subtle cyan outer glow."
    }
  ],
  "bbox_coord_space": "abs_centralized",
  "bbox_format": "yxyx"
}
```

##### 示例 5D-2：JSON 结构二（`abs` + `xyxy` 左上角像素坐标）

显式声明 `"width"` 与 `"height"`，以左上角为 `(0, 0)`，数组顺序为 **`[左 px1, 上 py1, 右 px2, 下 py2]`**：

```text
一幅由 [@artist1::1.35] and [@artist2::0.8] 于 2025 年绘制的、被评为最佳画质的动漫插画，画面视觉复杂度较高。
{
  "width": 1536,
  "height": 1024,
  "bbox_coord_space": "abs",
  "bbox_format": "xyxy",
  "summary": {
    "canvas": "single",
    "palette": [
      "#141A29 deep wet asphalt and steel bridge shadow base",
      "#3AA6FF cool cyan neon rim light from left",
      "#D9385A warm magenta signage reflection on right"
    ],
    "caption": "Wide graphic anime illustration of two girls standing back-to-back under a neon-lit railway bridge at night."
  },
  "items": [
    {
      "label": "character",
      "bbox": [92, 164, 707, 1004],
      "caption": "Left girl with long silver hair in a dark navy high-collared coat, holding a glowing cyan baton at her side and glancing left."
    },
    {
      "label": "character",
      "bbox": [830, 184, 1444, 1004],
      "caption": "Right girl with short crimson hair and black headphones around her neck, wearing a cropped dark jacket and looking back toward the viewer."
    },
    {
      "label": "text",
      "bbox": [461, 41, 1075, 154],
      "text": "MIDNIGHT LINE",
      "caption": "Clean bold white sans-serif title centered near the top edge with subtle cyan outer glow."
    }
  ]
}
```

直接贴这两种 JSON 时，模型主要读取里面的 `caption`、`palette` 与 `text` 语义，像素数值本身不触发 Nibbles 原生 `0–1000` 空间锚定；若把同一组坐标换算为行内格式（对应 `[bbox:60,160,460,980]`、`[bbox:540,180,940,980]` 与 `[bbox:300,40,700,150]`），即可触发原生粗定位。具体换算见第六章「MOSS-Image → Nibbles」。

---

## 四、画内文字渲染、`text` 语法与语种支持边界

Nibbles 排招牌、画杂志刊头、写漫画气泡和 UI 读数都极其能打，但在往画面里印字之前，务必把语种边界和 `text` 写法先摸透。

### 1. 各语种出字支持现状（区分「提示词语言」与「画内出字语言」）

**写提示词本身的语言**（中、日、英）和**真正要印到画面上的文字语言**是两码事：你可以全程用简体中文把构图和人物写得天花乱坠，但引号里要求模型「画出来」的那几个字，三语表现差距极其悬殊：

| 画内出字语种 | 当前支持表现 | 实战建议 |
| --- | --- | --- |
| **英文（English）及数字/符号** | **极其稳健（首选）** | 海报大小标题、多词副标题、UI 读数（`"ISSUE 09 // 2026"`、`"WORLD LINE 1.048596"`）、霓虹灯牌与英文台词拼写准确率最高 |
| **日文（假名 + 常用日文汉字）** | **支持较好** | 平片假名、漫画拟声词（`「ドキドキ」`）及短句日文（`「本日休業」`、`「放課後」`、`「遅刻しちゃう！」`）笔画还原明显胜过中文 |
| **简体中文 / 繁体中文** | **目前支持偏弱** | 简繁汉字（尤其多笔画字或三字以上长句）极其容易缺笔少画、粘连成外星「伪汉字」。**强烈建议优先用英文或日文出字**；实在非出中文不可，仅限 1–2 个笔画简单的大号粗体主标题，或直接画空白招牌/空气泡留给后期嵌字 |

### 2. 指定画内文字的三种 `text` 写法

无论哪种写法，**需要渲染出来的原文都必须用引号（`"..."` 或 `「...」`）原样括死**，千万别让模型临场自由发挥。对容易糊掉的细字，顺手把 `text "..."` 整段包进 `[...::1.25]` 提权。

#### 写法一：Tag / `Tag + NL` 中的 `text "..."` 触发语法

前半段放语种与载体标签（`english text` 或 `japanese text`，配合 `speech bubble`、`sign`、`poster`、`print` 等），紧接 **`text "具体文字"`**（或 `[text "具体文字"::1.25]`）；后半段英文自然语言统一用 `reading "具体文字"`——**绝对别连写成 `reading text "..."`**，不然模型一本正经把单词 `text` 也一起印进气泡里，那可就极其社死了：

```text
anime illustration, best quality, low visual complexity, year 2026, [@artist1::1.3], [@artist2::0.8], 1girl, solo, english text, speech bubble, [text "COFFEE BREAK"::1.25],

A short-haired girl in a barista apron stands against a warm cream background holding up a steaming mug with a cheerful wink. Above her left shoulder floats a clean rounded white speech bubble with bold dark brown sans-serif lettering reading "COFFEE BREAK", while the front pocket of her apron features a small printed badge reading "CAFE 07".
```

#### 写法二：纯自然语言中的 `text "..."` / `reading "..."` / `文字原文为“...”`

在句子里把**载体材质 + 字体风格 + 排版方向 + `text "..."`（或 `reading "..."`）**一口气交代得极其明晰，兼顾五项要素：
1. **载体与层级**：印在实物表面（木牌、袖章、路牌、屏幕），还是悬浮在最上层的平面海报字 / HUD 界面（`superimposed graphic overlay`）。
2. **位置与留白**：左上、底部通栏还是人物侧上方，确保底层干净、绝不压人物五官。
3. **字体与颜色**：粗体无衬线黑体（`bold sans-serif`）、衬线明朝体（`Mincho serif`）、等宽数码体（`monospace`）、手写粉笔字及颜色描边。
4. **横竖排与行数**：横排（`horizontal`）还是竖排（`vertical`）、单行还是两行、居中还是靠边对齐。
5. **引号内的英 / 日原文**：例如 `with bold white sans-serif text "NIGHTFALL"`、`a dark enamel sign reading "OPEN 24H"`、`文字原文为「放課後」`。

```text
...（前接画面主体与雨夜街景描述）

Superimpose a clean minimal magazine layout directly over the scene while keeping the figures and wet street clearly visible underneath. At 85 percent of frame height, draw a thin ivory horizontal rule across the lower width. Resting above the left end of the rule, set [large wide-tracked ivory Mincho serif title text "NIGHTFALL"::1.25] on a single horizontal line, with smaller compact sans-serif subtitle text "ISSUE 04 — AUTUMN ARCHIVE" aligned neatly below the rule.
```

#### 写法三：搭配 `[bbox:x1,y1,x2,y2]` 独立文字框（多处排版首选）

一张图里同时排主刊头、侧边副题、刊号条码或多个对白气泡时，给每处文字**单独开一个 `[bbox:...]` 框**是最稳、最干净的解法。中文正文里直接嵌英日原文即可绕开伪汉字：

```text
一幅由 [@artist1::1.35] and [@artist2::0.8] 于 2025 年绘制的、被评为最佳画质的动漫插画，画面视觉复杂度高，采用 2:3 竖幅时尚杂志封面排版与近景半身构图（画幅 896 × 1536）。

[bbox:0,0,1000,1000] 洒满午后斜阳的古典玻璃花房室内背景，墨绿铸铁玻璃窗格透下清澈光束，空气中漂浮着细微光尘与盛放的白色山茶花枝叶;

[bbox:120,170,880,980] 位于画面中央偏下的银发少女近景半身像，微抬下颌凝视镜头，冰蓝色眼眸清透；身穿剪裁利落的珍珠白立领系带披肩，发梢与肩头被花房顶光勾勒出柔和轮廓（注意人物头顶与左右边缘留出干净暗部空间供杂志文字排版）;

[bbox:60,35,940,155] 位于画面最顶部的杂志主刊头文字字形本身，采用高级感细衬线体大写英文设计，纯白色字形，横排居中单行，[text "FLORA NOIR"::1.3];

[bbox:55,210,130,540] 位于画面左侧边缘中上部的竖排日文专题小字，纤细纯白明朝体，从上至下竖排单列，文字原文为「硝子と春昼の記憶」;

[bbox:50,875,310,955] 位于画面左下角的白色极简杂志条形码贴标载体，印有清晰黑白竖纹条形码与上方横排黑色无衬线英文小字 text "ISSUE 09 // 2026";
```

### 3. 漫画三轨文字分离、负面提示词协同与无字排除

- **有字画面，第一反应就是掀开负面栏删掉 `text`**：只要画面要出海报标题、招牌或台词，立刻去 `Negative Prompt` 删干净 `text`（画对白气泡顺手把 `speech bubble` 也清掉；只留 `unreadable gibberish, furigana, watermark` 拦乱码和野生水印）。一边在正面求着出字、一边在负面拿棍子往外轰 `text`，这种左右互搏真是极其让人想哈气。
- **多格漫画的三轨文字分句**：对白、旁白和拟声词载体完全不同，务必分句拆清：
  - **对白气泡**：`a vertical white speech bubble near [角色] reading "……"`（写明尾巴指向）；
  - **旁白方框**：`a rectangular caption box in the upper corner reading "……"`；
  - **开放式拟声词（SFX）**：写 `free-standing bold handwritten manga sound effect text "ドキドキ" integrated into the scene near ...`，**千万别混入 `speech bubble`**，否则好好的手写拟声词会被强行关进白气泡。
- **无字插画避坑（管住正面那张嘴）**：纯插画怕角落冒出伪签名，**绝不要在正面写“无文字 / 无签名 / free of text, watermarks”**——正面出现 `text`、`signature`、`watermark` 反而极其容易被注意力反向激活，把角落乱码直接招魂出来。正面只管写干净背景与留白边界；平时先靠默认负面兜着，真冒出签名或水印再单补 `signature`、`watermark` 或 `username` 进负面框。

---

## 五、参考图、图像编辑与分区画师串

到了这一章，可玩性会极其暴力地拉升一个量级——画风参考用来把样图的笔触、材质和配色借去画全新内容；角色参考用来把同一张脸稳稳送进新场景与新动作；图像编辑（`Edit`）则在底图上精准动刀改光、换材、换人或重绘画风；想在一张文生图里给不同人物、前景或分镜各自套上不同画风，直接拿第三章的 `[bbox:...]` 上分区画师串。

先看清下面六路打法各自管什么，入口选对了，一半麻烦直接省掉：

| 创作需求 | 对应功能 | 核心写法 | 对应小节 |
| --- | --- | --- | --- |
| 让新场景沿用一张或多张样图的画风 | **画风参考** | 上传样图并调强度/还原度，正文描述全新内容 | 第 1 节 |
| 同一角色换服装、换动作或换场景 | **角色参考** | 上传清晰单人设定图，正文保留高辨识外貌并写新场景 | 第 2 节 |
| 底图改光、换材质、局部改色或叠加特效 | **单图 Edit** | 指明改动目标、受光/材质细节与锁定不变项 | 第 3 节 |
| 保留底图构图与主体，切换整体画法 | **画风编辑** | 指定目标媒介笔触、`@artist` 画师串或第二张画风图 | 第 4 节 |
| 换人、只换衣、姿势迁移、线稿、合影与多图合成 | **多图 Edit** | 按界面图号分配每张图的职责，再交代站位与动作 | 第 5 节 |
| 同一画布内不同区域采用不同画师或画法 | **文生图 + BBox** | 全局写公共关系（不挂全局画师），框内就近写画师与画法 | 第 6 节 |

---

### 1. 画风参考（Style Reference）

以支持画风参考的 `Nibiru 9EP` 为例，面板最多能挂 4 张样图并各自独立调权。千万别一上来就恨不得把四张图全怼满——先拿单图把笔触边界和构图泄漏摸得极其透彻，再考虑加第二张补线条或色板。

#### （1）单图起步与对照方式

1. **挑图避开大脸特写**：想借透明水彩的纸纹和边缘积色，就挑笔触交代得极其清楚、非大脸特写的风景或中景图——不然新图一出来，你根本分不清它是借来了水彩笔触，还是顺手把样图那张脸一起拐过来了。
2. **先撤 `@artist` 并写反差极大、极其不同的新题材**：正文别挂画师串免得和参考图掐架，直接写一个与样图八竿子打不着的新场景（比如样图是室内人像，正文写雨后海港），让样图专心给画法、正文专心给主体和摆位：
   ```text
   An anime illustration rated as best quality, year 2026.
   雨停后的海港远景。左下角停着一辆橙色自行车，右侧是白色灯塔。
   水面占画面下半部，一条细长的倒影从塔底延伸到近岸。清晨的光从左侧照来。
   ```
3. **固定变量单步比对**：锁住画幅、正文与种子，依次对照关闭参考、开启单图与微调单个参数的结果，紧盯屋顶边缘、阴影过渡与纸面肌理，顺带查一眼样图里的旧家具或旧人物有没有偷偷溜进来。

#### （2）核心参数与多图混搭

| 参数 / 写法 | 位置 | 调整策略 |
| --- | --- | --- |
| **单图强度 / 权重** | 参考图旁滑块 | 想紧贴样图笔触可以从 `2` 试起；一旦样图人物或道具开始往新图渗，往下压一点 |
| **还原度（Fidelity）** | 参考面板 | 画法已经极其到位，但新图死板照搬了样图的机位、衣领或构图时，先只调低还原度 |
| **正文 `[@artist1::1.2]`** | 正向提示词框 | 混用画师串时若文本画师直接盖过样图，先撤掉画师串确认单参考图基准 |

- **同风强化**：挂两张画风一致、但题材和构图完全不同的样图，笔触会极其稳固，也更不容易死抄某一张构图。
- **双风混搭**：先单张各跑一轮摸清 A、B 各自的脾气再合体。比如馋 A 的勾线和 B 的色调，合并后 B 的人物却跟着窜了出来——别慌，单独把 B 的强度往下按一点就行。

---

### 2. 角色参考（Character Reference）

角色参考第一铁律是挑一张五官、发型与标志配饰都极其清晰的**单人图**。它不仅认脸，还经常热情过头把原图的衣服和笔触顺手一起捎过来；需要跨场景换装时，正文只留该角色最具辨识度的先天特征，新衣服与新场景全部重新写实。

**示例（棚拍人像 → 雨夜车站换装中景）**：留住齐下巴黑短发、细圆眼镜与左耳小银环，原外套直接换深绿连帽雨衣：

```text
同一位成年女性，齐下巴的黑色短发，细圆眼镜，左耳一枚小银环。
她穿深绿色连帽雨衣，侧身站在露天月台上，右手抬起车票，回头看向驶来的列车。
中景，平视，雨棚的倒影落在她身后的积水中。
```

**常见偏差与修正**：
- **画风像得极其逼真，人却认不出来了**：先退回单人极简背景，把发际线、镜框形制与耳饰写得极其具体，稳住脸再加动作；挂了多张参考图时立刻清掉含其他人物的图。
- **脸对上了，旧衣服却死粘着不肯脱**：正文彻底别提旧衣服，必要时给新服装提权 `[深绿色连帽雨衣::1.25]`。若本来就想保住整幅原图、单换一件外衣，直接切去下文第 3 节或第 5 节的 Edit 换衣指令。
- **想让两个角色各自演各的**：别跟角色参考死磕，直接进第 5 节多图 Edit，按「图 1 的人」「图 2 的人」划清站位和动作。

---

### 3. 单图编辑（`Nibiru 5EP Edit`）

拿 `Nibiru 5EP Edit` 在已有底图上改光、换装、换材质、改季节或叠特效，效率极其高——用不着重新写画师与质量开头，直奔主题下编辑指令就行。最顺手的是下面三类句式：

#### （1）明确改动目标并锁定不变项

先把「什么改成什么」以及新光源怎么打到周边受光面交代透，最后半句话把不准乱动的人物五官、姿势、构图边框或原有文字死死锁住：

- **英文改光示例**：
  ```text
  Transform the bright daytime sunlight across the meadow and character into a deep starry twilight night. Make the brass lantern in her hand blaze with warm golden candlelight, casting realistic amber highlights and soft shadows across her face, silver hair, and knit cardigan, while keeping her pose, facial expression, outfit design, and background composition completely unchanged.
  ```
- **中文换装 / 改材质示例**：
  ```text
  把主图人物身上的深色校服外套替换为半透明的浅蓝色轻薄纱质披肩，保留内搭白衬衫，并让人物的面部五官、发型、手部动作以及背后的教室窗景完全保持不变。
  ```

#### （2）逐行增量叠加元素

要在原图基础上叠加电弧、火星、雨丝、薄雾或镜头眩光，按行逐条列出新增元素就极其清爽；涉及多层景深追加时，用「在保留图1中的……与背景的基础上，继续添加以下元素」起头，按前景、人物周围、远景依次落笔：

```text
thin arcs of crimson energy crawling along the blade edge.
glowing orange embers drifting upward from the bottom of the frame.
a subtle horizontal anamorphic lens flare cutting across the dark background.
```

```text
在保留图1中的黑发摄影师、木栈桥和原画幅的基础上，继续添加以下元素。
前景有几片被风吹过镜头的芦苇叶，稍微虚化。人物面前留出清晰的视线。
远处水面升起一层薄雾，只遮住对岸建筑的下半部。原来照在脸上的光保持不变。
```

#### （3）按部件改材质、局部改色与线稿上色

给复杂器物换材质时，最忌讳笼统写一句“更有质感”——**按部件拆开写高光宽窄、边缘锐度与表面织纹**，成图精准得极其赏心悦目：

```text
保留收音机的轮廓、按键位置、观察角度和桌面阴影。
把外壳改成深蓝亮漆，顶部留一条宽而柔和的高光。
旋钮改成拉丝铝，边缘出现短而亮的细线。扬声器网罩保持哑光黑，能看见织纹。
```

- **局部改色**：整个人物反色直接写「把图1角色的所有颜色变为反色，其他不变」；单改外套布面写「把外套的蓝色布面换成暗红色，白纽扣、肤色和背景不变」。
- **线稿上色**：按部件指定填色并钉死线稿质感，如「沿用原线条，外套填墨绿，内衬填米白，保留纸张白底与原线宽」。

---

### 4. 画风编辑：保留构图与主体，切换整体画法

上传底图后，直接用「把图1重绘成……，保留……」把画面换皮重画。目标画风有三种极其常用的指定办法：

#### A. 直接描写目标媒介的可见特征

别再写什么虚无缥缈的“画得更高级”了——换成目标媒介肉眼一眼能抓到的物理特征（水彩边缘积色与纸白、木刻粗线与排线、平涂硬边阴影），模型才听得极其明白：

```text
把图1重绘成透明水彩。屋顶边缘有少量深色积色，远处的树丛湿画晕开，天空留出纸白。
保持街角的透视、红色店门的位置、行人的姿势和原来的画幅。只改变笔触与上色方式。
```

#### B. 用 `@artist` 画师串指定目标画风

英文直接用 `Change the style of Image 1 to …` 接画师串；中文把画师权重、年份与画质一并放进改画句，**务必让画师名和改画动词待在同一句里**。想要清爽平涂效果时，顺手把 `high visual complexity` 摘掉，正文只留构图与保留项：

```text
Change the style of Image 1 to an anime illustration drawn by @artist1 and @artist2.
Keep the framing, facial expression, silhouette and background layout of Image 1.
```

```text
把参考图1的画风改为由 [@artist1::0.85] 和 [@artist2 (alias)::0.7] 共同绘制的动漫插画，
year 2026, best quality, high visual complexity。保留构图、人物朝向和外套轮廓。
```

#### C. 用第二张参考图提供画风

```text
以图1的街角为底图，保留机位、招牌轮廓、门窗数量和行人的位置。
只借用图2的粗墨线、两级阴影和纸张颗粒。画面中的建筑和人物仍取自图1。
```

要是图 2 里的人物或建筑不请自来跑进了底图，把笼统的「参考图 2」收紧成具体笔触与影调词（如「只沿用图 2 的粗墨线和两级阴影」），再强调建筑与人物统统取自图 1。

---

### 5. 多图编辑：换人、换衣、姿势迁移、线稿与多图分工

多图 Edit 严格跟着界面槽位顺序写 `图1`、`参考图2` 或 `Image 1`、`Image 2`；图序反了，正文里的编号也同步对调。下面以图 1 为底图、图 2 为角色设定图展开。

#### A. 同一底图，换人与只换衣只差一句

最简换人只需一句「将图1的角色替换成图2的角色，保持背景不变」；如果图 2 是角色三视图，极其有必要补上一句「图2是同一人的正面、侧面和背面，成图只出现一人」，不然画面一口气站出三个分身，场面可就滑稽了。

- **换人，沿用图 1 动作与背景**：
  ```text
  以图1为底图。只把画面中央的摄影师换成图2的人物，脸型、短发、深绿外套和银色胸针取自图2。
  使用图1的半身取景、向左转身的姿势、闭嘴微笑、右手握相机的动作和傍晚侧光。背景不变。
  ```
- **只换外套，保留图 1 原人物**：
  ```text
  只把图1中摄影师的外套换成图2的深绿风衣，采用图2的翻领、双排扣和袖口剪裁。
  保留图1人物的脸、发型、表情、握相机的动作和背景。风衣袖子跟随图1弯曲的手臂。
  ```

看清一字之差：换人写「人物取自图2」，换衣写「外套取自图2」。要是只换衣服却连脸也跟着换成了图 2，把翻领、双排扣、袖口这些服装细节拆出来列在衣服后头，再把脸与发型死死锁给图 1。

#### B. 姿势迁移 + 输出纯净黑白线稿

英文直接用 `Use Image 1 as composition reference only and Image 2 as character design reference only.` 开门见山，后面顺次写透视动作、角色设定与线稿边界：

```text
Use Image 1 for the upper-body framing, foreshortening and the hand reaching toward the viewer.
Take the face, short hair, jacket and mechanical glove from Image 2. Show one person.
Render clean black-and-white line art on white paper, with crisp outlines and fine interior lines.
Leave the shapes unfilled. No grayscale shading or screentone.
```

手往镜头前探时，连透视一起写成 `the hand reaching toward the viewer, strong foreshortening` 张力才够；只要干干净净的纯黑白线稿，结尾务必留着 `Leave the shapes unfilled. No grayscale shading or screentone.`。

#### C. 两人合影与三图分工

- **两人合影**：把「替换」改成「合影」，给两人安排互不撞车的动作，再塞一件共同互动的道具把两人扣进同一场景：
  ```text
  让图1的摄影师和图2的画家在灯塔前合影，画面中只有两人。
  左侧是图1的摄影师，双手举着展开的地图。右侧是图2的画家，用右手指向地图上的海湾。
  两人一起低头看同一张地图，海风从左侧吹来。
  ```
- **三图分工**：三图同时上阵时，第三张只许承担**单一维度**（比如纯画法），千万别让它同时管脸、管衣又管构图：
  ```text
  沿用图1的窗边构图、半身景别和手臂动作，把窗边的人换成图2的画家，保留图2的短发与围裙。
  最后沿用图3的木刻画法，以粗黑轮廓和疏密排线表现明暗。窗框、桌子和手的位置仍按图1。
  ```
  哈……三张图一起怼进去要是开始串脸，说明模型看着三根逗猫棒同时晃有点分神——干脆拆成两步走，先用图 1 和图 2 把人与动作合得极其稳当，再拿合成图作底图单独套图 3 的画风编辑，省心得很。

#### D. 四图三人：身份、姿势与画风精确配对

图 1、图 2、图 4 各自给出三位角色，图 3 给出双人前景姿势与街景背景，整张图统一走图 4 画风。下笔前先按成图站位配对得极其清楚，再按「左前方 → 右前方 → 中间偏远 → 统一背景与画风」顺着写：

| 成图位置 | 身份与服装 | 姿势来源 |
| --- | --- | --- |
| 左前方 | 图 1 的黑发摄影师 | 图 3 左边的人 |
| 右前方 | 图 4 的白发画家 | 图 3 右边的人 |
| 中间偏远 | 图 2 的棕发向导 | 单独写动作，避免复制前景姿势 |

```text
画面中共三个人。左前方是图1的黑发摄影师，采用图3左边那个人抬手的动作。
右前方是图4的白发画家，采用图3右边那个人伸手的动作。两人面对面。
图2的棕发向导站在两人之间偏远的位置，双手捧着地图，身形比前两人小。
三人分别保留图1、图4、图2各自的服装。背景沿用图3，去掉中间的斜分隔线，整张图按图4的画风绘制。
```

三人同框时，中间偏远那位极其容易和右前方长成双胞胎——单拎出来写清棕发、双手捧地图和更小身形，立刻跟右前方的白发伸手拉开鲜明区隔。

---

### 6. 分区画师串（文生图 + BBox 区域级画风隔离）

整张图统一笔触用全局画师串；想在一张文生图里让左右双人、人物与背景，甚至同一人身上不同部位各自挂不同画师，直接把 `@artist` 塞进各自的 `[bbox:...]` 框里。总纲极其明确：**全局只写人数、构图与公共关系（绝不挂全局画师串），框内就近写位置、对象、画师、画法与动作**。框内多画师权重各自独立，完全不用凑和为 `1`。

三种高频单框基础句式（单画师 / 多画师加权 / 无纹理中缝）：

```text
[bbox:0,0,480,1000] 左侧的旧车站，由 @artist1 绘制，透明水彩，屋檐边缘轻微积色;
[bbox:520,0,1000,1000] Right panel, drawn by [@artist2::1.25] and [@artist3::0.8], black ink with fine crosshatching;
[bbox:480,0,520,1000] 两幅画之间是一条笔直、无纹理的纸白中缝;
```

#### A. 同画布双联 / 三联对比两组画师串

单纯对比两组画师串的脾气时，左右两栏保持题材、配色和光向完全一致，只换画师名；想玩出极其抓眼的媒介冲撞，则可以像下面这样直接拉满左彩右黑白的反差：

```text
一张横向双联画，左右各画一次同一座海边灯塔。两栏均为平视，塔顶高度一致，光从左上方来。
[bbox:0,0,495,1000] 左半幅，由 @artist1 and @artist2 绘制。全彩透明水彩，青色海面，橙色塔顶，云层边缘柔和;
[bbox:505,0,1000,1000] 右半幅，由 @artist3 and @artist4 绘制。黑白木刻，天空留白，海浪用密集短排线表现;
[bbox:492,0,508,1000] 画面正中一条细直分隔线，从顶部贯穿到底部;
```

**扩展为三联画**：三栏横向直接切为 `0–315`、`350–650`、`685–1000`，两道中缝（`315–350`、`650–685`）随你写成纸白、金边或碎玻璃；想让三格长成三张气质迥异的独立插画，再给每栏单配景别、地平线高度与主色调。

#### B. 双人同框不切画（连续场景分区画师）

让同框双人、共用雨伞和背景各自挂画师、整幅图又严丝合缝连成一气，**全局开头千万别出现「左右两幅」「分栏」这类切画词**——先交代互动关系和共用道具，再按背景、伞面、左人、右人叠框：

```text
一幅连续的双人半身插画。雨中两人共撑一把透明长柄伞，左侧的人把伞倾向右边，右侧的人抬头看他。
[bbox:0,0,1000,1000] 背景是太阳雨中的街角，由 @artist1 and @artist2 绘制，青灰色水彩晕染，右上方夕阳映在积水里;
[bbox:145,0,985,365] 画面上方唯一的透明伞面，由 @artist3 and @artist2 绘制，水珠边缘折射金色光点;
[bbox:25,125,455,1000] 左前景的黑发青年，背对镜头，右手握住伞柄，左肩被雨打湿。由 @artist1 and @artist4 绘制，轮廓简洁;
[bbox:455,165,935,1000] 右侧棕发青年站在同一把伞下，面向左侧，抬眼看向握伞的人。由 @artist5 and @artist6 绘制，发梢有暖色透光;
```

这套思路拿去做**景物分层**也极其好使（远景海天 → 近处坡道 → 人物与自行车 → 手中汽水瓶折光）。全景框和局部框尽管重叠，别让两个框给同一只手下相反指令就行。

#### C. 同一人物跨越多画风区（同心圆）

先在全局段把「**一个人物、一条连续轮廓、同一光源**」焊死，每个环带框里只写落进这一圈的部位——千万别在每个框里重新介绍一遍完整人物，不然画面给你切出三个同心套娃：

```text
A square poster, one continuous upper-body portrait of a violinist. One face at the center.
The silhouette and violin strings continue across three concentric rings. Light comes from the upper left.
[bbox:0,0,1000,1000] Pale ivory background, thin concentric circles centered on the face;
[bbox:90,90,910,910] Outer ring, coat edges and the far end of the bow, drawn by [@artist1::1.4] and [@artist2::0.85] in [flat geometric color blocks::1.3];
[bbox:240,240,760,760] Middle ring, shoulders, collar and violin body, drawn by [@artist3::1.35] and [@artist4::0.9] in graphite crosshatching;
[bbox:370,370,630,630] Innermost circle, the same face and fringe, drawn by [@artist5::1.4] and [@artist6::0.85] in luminous painterly color;
```

要是只画出了几圈细圆线、各环笔触没拉出反差，先把风格差距最大的两组画师放到左右双栏里把权重调顺，再套回同心圆。

#### D. 单人六区画风（头、躯干、双腿左右分画法）

全局段先立住正面站立的单一完整人物与连续轮廓，随后按「左半脸 → 右半脸 → 左半身 → 右半身 → 左腿 → 右腿」六框直给部位与媒介：

```text
一个正面站立的全身人物，从头到脚轮廓连续，左右肩同高，双脚落在同一地面上。只有绘画媒介发生变化。
[bbox:0,0,500,250] 头部左半，细铅笔线;
[bbox:500,0,1000,250] 头部右半，透明水彩，双眼保持在同一高度;
[bbox:0,250,500,600] 左半身，深色版画排线;
[bbox:500,250,1000,600] 右半身，平涂色块，衣领和腰带跨过中线连续相接;
[bbox:0,600,500,1000] 左侧裤腿和鞋，粗颗粒蜡笔;
[bbox:500,600,1000,1000] 右侧裤腿和鞋，柔和粉彩;
```

纵坐标 `250` 和 `600` 大致卡在颈部与腰部附近，换人物头身比或景别时跟着上下挪动分界即可。完整英文成稿及与 NAI5 多角色栏的迁移对照见第六章示例 C。

---

### 7. 参考、编辑与分区常见问题排查

| 常见现象 | 优先调整项 | 核查重点 |
| --- | --- | --- |
| **新场景照搬了画风参考图构图** | 调低参考面板的**还原度（Fidelity）** | 机位、衣领、建筑轮廓或家具布局是否仍被复刻 |
| **画风极其到位，人物却变成参考图里的角色** | 换用同画风、非大脸特写的风景或异主体样图 | 新人物的发型、镜框与配饰能否完整保住 |
| **多图换人把原图背景也一锅端了** | 将图 2 职责收窄为脸型、发型、服装，明确背景沿用图 1 | 地平线、窗框、栏杆与主光方向有没有漂移 |
| **合影里两人动作或服饰互相串台** | 每句都带齐图号、左右方位与具体动词，删掉含糊的「他 / 她」 | 手部动作、视线落点与共用道具分别归谁 |
| **分区画风全糊成同一种笔触** | 移除全局画师串，只留框内画师并拉大画法反差 | 左右两栏画同一主体时能否清晰分离 |
| **画风分开了，人物身体却从中间裂开** | 删掉分栏、隔断、独立画框等词，全局强调单一连续轮廓 | 双眼高度、衣领、腰带与外轮廓线能否接上 |

验收多图换人或换装成败，按**身份、姿势、衣服、构图、画法**五个维度逐项挑刺就极其准——比如脸像图 2、手势也跑成了图 2（而你明明要沿用图 1 的手势），说明身份过了、姿势没锁死，只回去把动作来源那一句拧紧就行。

---

## 六、其他模型语法迁移对照

Nibbles 的文本编码器对 NAI、MOSS、Anima、光辉系等平台的标签、短语与自然语言都能直接看懂，迁移门槛其实极其友好，差别主要在各类词条与画师组合的响应强弱。按需求选两种粒度即可：

1. **直接沿用原正文**：保留原纯 Tag、`Tag + NL` 或自然语言正文，把**开头换成 Nibbles 约定模板**（`anime illustration` + `@artist` 去下划线，全局画师前置或后置 + `best quality` / `visual complexity`），**正数权重改 `[text::weight]`**，负面沿用网页默认。跑完一轮再按响应强弱微调个别权重。
2. **结构化改写**：原串在多人同框、复杂遮挡或精细版式上拉胯时，把零散标签并成自然语言句子，或按 `0–1000` 坐标加上 `[bbox:...]` 分框。

若原工作流还绑着参考图、角色位置栏、强度滑块或局部遮罩，迁移时文字按本章改写，图像条件和参数在 Nibbles 对应参考图或 Edit 界面重新配置即可（分工见第五章）。

---

### 1. NAI（NovelAI v3 / v4 / V5）→ Nibbles

NovelAI 主要有两代常见写法：
- **v3 / v4 传统纯 Tag 流**：全标签堆叠，重度依赖 `artist:`、`1.4::tag::`、`-0.8::tag::`、`{{{}}}` / `[[]]` 与满屏下划线。
- **NAI V5（及 v4.5 过渡）`Tag` / `Tag + NL` 流**：自然语言与多语理解大幅增强，既支持去下划线纯 Tag，也广泛采用**「前半段外观/构图 Tag + 后半段动作互动与氛围自然语言（`Tag + NL`）」**，配有 `low / medium / high / ultra complexity`、`top aesthetic`、末尾 `Text: ...` 以及 UI 独立多角色框（主框 `Base Prompt` 管场景画风，[各角色栏 Character Prompts](https://docs.novelai.net/en/image/multiplecharacters/) 管各独立角色特征）。

迁入 Nibbles 时按表逐项转换，思路极其利落：

| NAI（v3 / v4 / V5）原语法 | Nibbles 目标语法 | 迁移转换要点 |
| --- | --- | --- |
| `artist:foo_bar` / `artist:foo bar` | `@foo bar` | 去掉 `artist:` 前缀，下划线改空格，统一加 `@`；带消歧括号写作 `@foo (bar)` |
| `1.4::tag or sentence::` | `[tag or sentence::1.4]` | 双冒号移入方括号内；`1::tag::` 直接写 `tag`；超 `2.0` 的大权重回调至 `1.2–1.5` |
| `-0.8::censored::` / `-1.5::blurry::` | 先从正面移除，负面沿用默认值 | 若画面确实反复出现具体干扰（如发糊），再单补 `blurry` 入负面栏，数字与双冒号一并去掉 |
| `{tag}` / `{{{tag}}}`（花括号加权） | `[tag::1.15]` ～ `[tag::1.3]` | 去掉多层花括号套娃，改为显式正数方括号权重 |
| `[tag]` / `[[tag]]`（NAI 方括号降权） | `[tag::0.85]` 或直接删去 | NAI 单层方括号 `[ ]` 表降权，Nibbles 需带 `::正数` 才生效 |
| `\| girl, ...` / `\| Character 1:` 管道符角色槽与独立角色栏 | 按实际人数组织描述或 `[bbox:...]` 分框 | 多人同框时将每个独立角色转为各自 `[bbox:...]` 框（示例 B）；同一人物混多种画风必须合并为单一主体，见示例 C |
| V5 复杂度：`low / medium / high / ultra complexity` | `low visual complexity` / `high visual complexity` | Nibbles 固定带 `visual` 且仅高低两档：`medium` 直接省略，`ultra` 改 `high visual complexity` 并在正文写满前中远景细节 |
| V5 质量词：`best / amazing quality, very / top aesthetic, masterpiece` | 只留一个 `best quality` | 删掉 `top aesthetic`、`amazing quality` 等同义叠加词，开头只留一项画质约定 |
| V5 纯 Tag 或 `Tag + NL`（前 Tag 后句子） | Nibbles 纯 Tag、`Tag + NL` 或纯 NL | **NAI5 的 `Tag + NL` 与 Nibbles 极其契合**：换掉开头质量与画师格式，后半段自然语言动作/光影句直接复用 |
| V5 末尾文字语法：`text, english text, ... Text: XXX` | 自然语言载体描述 + `reading "XXX"`（可配 `[bbox:...]`） | 去掉末尾裸写的 `Text:`，写明载体、位置、字体并用引号包住 `"XXX"` |
| V5 `transparent background` / `alpha transparency` | `low visual complexity` + `against a pure white background` | Nibbles 不直出透明通道，需要抠图立绘时改用纯白干净背景 |

#### 迁移步骤

1. **换开头与复杂度**：把开头的 `masterpiece, best quality, top aesthetic, high complexity` 换成 `An anime illustration rated as best quality, with high visual complexity, year 2025`（原串是 `medium complexity` 就直接省略复杂度词）。
2. **转画师与清下划线**：所有 `artist:xxx` 改 `@xxx`，残留的 `_` 全改空格；全局画师串前置后置任选。
3. **统一括号权重并剥离旧负权**：`{}` / `[]` / `1.3::...::` 统一转 `[文本::数值]`（看编辑器变色）；`-数值::...::` 先从正面移除，负面用网页默认，真有顽固干扰再单补。
4. **整理正文结构**：纯 Tag 补齐开头直用；`Tag + NL` 原样保留混合形态；多角色分栏先数清楚画面到底有几个人——不同角色分 `[bbox:...]` 框，同一人多画风合并人物描述；`Text:` 改写成带载体和位置的引号原文。

#### 迁移对照示例 A：传统 NAI 纯 Tag 串 → Nibbles

- **迁移前（NAI 纯 Tag）**：
  ```text
  1.35::artist:artist_one::, 0.8::artist:artist_two_(circle)::, {{{best quality}}}, amazing quality, very aesthetic, 1girl, solo, {{{floating_hair}}}, white_dress, holding_staff, 1.3::glowing_butterflies, magic_particles::, -1.5::bad_hands::, -1::simple_background::, ruined_cathedral, moonlight, stained_glass, from_below
  ```
- **迁移后（保留纯 Tag 习惯，或升级为 `Tag + NL`）**：
  - *纯 Tag 写法*：
    ```text
    anime illustration, best quality, high visual complexity, year 2025, [@artist1::1.35], [@artist2 (circle)::0.8], 1girl, solo, [floating hair::1.25], white dress, holding staff, [glowing butterflies, magic particles::1.3], ruined cathedral, night, moonlight, stained glass windows, low angle, from below
    ```
  - *`Tag + NL` 写法（推荐，构图更稳）*：
    ```text
    anime illustration, best quality, high visual complexity, year 2025, [@artist1::1.35], [@artist2 (circle)::0.8],

    A solo girl with [floating hair::1.25] in a flowing white dress stands inside a grand ruined cathedral at night, holding an ornate staff amid [glowing butterflies and magic particles::1.3]. Framed in a dramatic low-angle view from below, cool silver moonlight streams through tall stained glass windows across the stone pillars.
    ```
  *（负面保持默认就行；要废墟教堂纵深感，正面把石柱、花窗和月光写足，比往负面硬塞 `simple background` 管用得多。）*

#### 迁移对照示例 B：NAI v4.5 / V5（`Tag + NL` + `|` 管道符/多角色栏 + `Text:`）→ Nibbles

- **迁移前（NAI V5 管道符多角色写法）**：
  ```text
  best quality, top aesthetic, high complexity, artist:artist_one, {{artist:artist_two}}, [flat color], 2girls, workshop, warm indoor lighting, wooden workbench, blueprints, english text. Two girls are working together in a cluttered clockwork workshop at night, warm lamp glow. Text: GEAR LAB

  | Character 1 (UI 锚定左侧):
  girl, auburn hair, high ponytail, {{goggles on head}}, oil-stained overalls, white tank top. She leans over the workbench holding a brass wrench and grinning toward her partner.

  | Character 2 (UI 锚定右侧):
  girl, short silver hair, round glasses, dark vest, rolled sleeves. She holds up a glowing mechanical core and points at the blueprint with a calm expression.
  ```
- **迁移后（Nibbles `Tag + NL` + BBox 多角色与文字整合版）**：
  ```text
  An anime illustration rated as best quality, with high visual complexity, year 2025, drawn by @artist1 and [@artist2::1.2], [flat color::0.85], warm indoor lighting, cluttered clockwork workshop, wooden workbench, scattered blueprints. Two girls are working together in a warm lamp-lit clockwork workshop at night.

  [bbox:50,160,475,980] Standing on the left side of the wooden workbench, a girl with auburn hair in a high ponytail wears [brass goggles on her head::1.2] and oil-stained overalls over a white tank top, leaning forward with a brass wrench in hand and grinning toward her partner on the right;

  [bbox:525,175,945,980] Standing on the right side facing left, a girl with short silver hair and thin round glasses wears a dark tailored vest over rolled white shirtsleeves, holding up a softly glowing mechanical core while pointing calmly at an open blueprint on the table;

  [bbox:340,45,660,150] Mounted on the brick workshop wall above the workbench is a weathered dark-green metal placard with bold cream painted letters reading "GEAR LAB";
  ```

#### 迁移对照示例 C：同一角色六种画风（NAI5 主框 / 角色栏 → Nibbles 单人六区）

这是个极其考验架构理解的硬核玩法：以《命运石之门》的牧濑红莉栖为例，画面只画一位正面站立的完整单人全身像，让她的脸、躯干和双腿各分左右两半共六种画风，同时白大褂、领带、腰带和外轮廓跨区连贯不裂。以下左右一律按**看图人的左右**来算：

| 分区 | 画面左侧 | 画面右侧 |
| --- | --- | --- |
| 上段 `0–25%` | Z1　左半张脸：动漫赛璐璐 | Z2　右半张脸：写实 3D CG |
| 中段 `25–60%` | Z3　左侧躯干和手臂：铅笔草稿叠淡彩 | Z4　右侧躯干和手臂：波普漫画、彩色网点 |
| 下段 `60–100%` | Z5　左腿和靴子：复古 16-bit 像素画 | Z6　右腿和靴子：赛博故障、青色霓虹机甲 |

**主框、角色栏与 BBox 分区的核心区别**：NAI5 的角色栏生来就是给「不同的人」开的独立槽位——你硬把「一个人的六块画风」拆进六个角色栏，模型就会极其忠实地给你生出六张脸和一堆分身！四种典型填法的机制差异一眼见底：

| 写法 | 人物与六区画风的分布位置 | 典型成图倾向 |
| --- | --- | --- |
| **NB2（单主体 + Z1–Z6 或行内 BBox）** | 全局段写完整单人与连续轮廓，六区按部位分别加权画法并附坐标范围 | 稳稳守住单一完整人物，衣摆铅笔线与波普色块分区极其清楚；再按需收束网点外溢与像素高度即可 |
| **NAI5 A（单主框，无角色栏）** | 人物、服装与六区画风全部写在主框内 | 能保持单人站立，躯干左右画风拉开明显，但脸部两种画法较容易互相融成一片 |
| **NAI5 B（主框 + 1 个角色栏）** | 主框写六区画风，`Character 1` 单独写角色与服装 | 白大褂与人物剪影极其容易在左右重复复制，画面长出并排人影 |
| **NAI5 C（主框 + 6 个角色栏）** | 主框交代六区，`Character 1–6` 分别写同一人的半边脸、半身与双腿 | 每个角色栏都被当成独立人物槽，上方冒出多张脸，下方直接拆成几个不同画风的人 |

**从 NAI5 迁回 Nibbles 的三步改法**：

1. **按真实人数合并角色栏**：只画一个人就只写一次人物——把 `Character 1–6` 里反复抄写的 `girl, makise kurisu, steins;gate` 全部归并进第一段，后面六个区域只留身体部位和画法词。
2. **转正数权重并卸掉旧负权**：`1.2::rough pencil sketch, light watercolor style::` 改为 `[rough pencil sketch and light watercolor style::1.2]`；末尾整段 `-2::border, frame, grid lines, ...::` 干脆删净，正面死锁 `one continuous silhouette` 与 `continue smoothly across the centerline`，负面沿用默认。
3. **统一坐标制式**：原 NB2 串在文末用 `0.00–1.00` 小数标 `Z1–Z6`；改写为行内原生 BBox 时四个数各自乘 `1000` 取整即可（`[0.00, 0.00, 0.50, 0.25]` → `[bbox:0,0,500,250]`），两种方式择一使用。

**Nibbles 迁移成稿（行内 `[bbox:...]` 整数坐标版，竖图 `896 × 1536`）**：

```text
An anime illustration rated as best quality, with high visual complexity, year 2026.
A single full-body portrait of Makise Kurisu from Steins;Gate, standing straight in the center against a pure white background. She has long reddish-brown hair, a white lab coat over a white collared shirt, a red necktie, black shorts, black pantyhose and black boots.

One continuous silhouette from head to toe. Six art styles blend directly across the same figure. The eyes line up across the bridge of her nose. The shirt collar, belt and hem of the coat continue smoothly across the centerline.

[bbox:0,0,500,250] The viewer-left half of her face, [clean anime cel-shading style::1.2];
[bbox:500,0,1000,250] The viewer-right half of the same face, [realistic 3D CG rendering::1.2];
[bbox:0,250,500,600] The left half of her torso and the left sleeve of the lab coat, [rough pencil sketch and light watercolor::1.2];
[bbox:500,250,1000,600] The right half of her torso and the right sleeve, [bold pop-art comic style::1.2] with bright halftone dots printed on the fabric;
[bbox:0,600,500,1000] The leg and boot on the viewer's left, [retro 16-bit pixel art::1.2] from the hem of the shorts down to the sole;
[bbox:500,600,1000,1000] The leg and boot on the viewer's right, [cyberpunk glitch and neon mecha style::1.2] with glowing cyan lines following the contours of the leg;
```

这两处巧思极其管用：右侧网点专门收束到 `on the fabric`，把爱往白底狂飙的波普色块按回衣袖里；左腿像素风写透 `from the hem of the shorts down to the sole`，防止像素画缩成可怜一小块。改半身像时砍掉腿部两行再按新画幅重算纵坐标即可。想进一步把画法词升级为**分区画师串**，保住部位、在画法旁直接挂上各自画师：

```text
[bbox:0,250,500,600] The viewer-left sleeve of the same white lab coat, drawn by [@artist1::1.2] and [@artist2::0.8] in pencil and light watercolor;
[bbox:500,250,1000,600] The viewer-right sleeve of the same coat, drawn by [@artist3::1.2] and [@artist4::0.8] in bold pop-art colors with halftone dots;
```

##### 四组完整原串对照

下面四组一字未动保留同一人物设定与六区画法。其中 NAI5 B、C 里的 `Base Prompt:` 与 `Character 1:` 是界面分栏标头，粘贴时按栏填入正文，标头本身别复制进去。

**NB2（自然语言六区 + 文末 Z1–Z6 小数布局）**

```text
An anime illustration, rated as best quality, with high visual complexity, in year 2026. A single, continuous, seamless full-body illustration of Makise Kurisu from Steins;Gate. She stands straight in the center, from head to toe. She has long reddish-brown hair, wearing a white lab coat, white collared shirt, red necktie, black shorts, black pantyhose, and black boots. The background is a simple pure white studio.

Crucial Concept: This is ONE SINGLE character with perfect anatomy, but her body is visually divided into six distinct art styles that blend and transition directly into one another. There are absolutely NO border lines, NO grid lines, and NO text. The styles merge seamlessly at their boundaries.

Upper section (Head): The left half of her single face is in [clean anime cel-shading style::1.2]. The right half of her face is in [3D CG realistic rendering style::1.2]. 
Middle section (Torso): The left torso and arm are in [rough pencil sketch and light watercolor style::1.2]. The right torso and arm are in [bold pop-art comic style::1.2] with vibrant colors and halftone dots.
Bottom section (Legs): The left leg is in [retro 16-bit pixel art style::1.2]. The right leg is in [cyberpunk glitch and neon mecha style::1.2] with glowing cyan lines.

The character maintains a perfect continuous silhouette. The transitions between the 6 art styles are totally smooth and borderless. Masterpiece, sharp outlines, highly experimental visual impact, no watermark.

Composition bbox layout normalized to the frame: Z1 top-left face [0.00, 0.00, 0.50, 0.25]; Z2 top-right face [0.50, 0.00, 1.00, 0.25]; Z3 middle-left torso [0.00, 0.25, 0.50, 0.60]; Z4 middle-right torso [0.50, 0.25, 1.00, 0.60]; Z5 bottom-left leg [0.00, 0.60, 0.50, 1.00]; Z6 bottom-right leg [0.50, 0.60, 1.00, 1.00].
```

**NAI5 A（单主框，无角色定位）**

```text
1girl, solo, makise kurisu, steins;gate, full body, standing, straight on, centered, looking at viewer,
long reddish-brown hair, white lab coat, white collared shirt, red necktie, black shorts, black pantyhose, black boots,
simple background, white background,

A single continuous, seamless full-body illustration of Makise Kurisu standing straight in the center from head to toe with unified anatomy and a single unbroken silhouette. Her body is visually divided into six borderless art-style zones arranged in three vertical tiers and two horizontal halves that blend and transition smoothly into one another with no border lines and no grid lines:

Upper section (head and face, top quarter of the frame): the viewer-left half of her single face is rendered in 1.2::clean anime cel-shading style::, seamlessly transitioning across the nose bridge into the viewer-right half of her face in 1.2::3d cg, photorealistic rendering style::.

Middle section (torso and arms, upper-middle to hip level): her viewer-left torso, lab coat, and left arm are rendered in 1.2::rough pencil sketch, light watercolor style::, blending smoothly across her red necktie and shirt center into her viewer-right torso and right arm in 1.2::bold pop-art comic style, vibrant colors, halftone::.

Bottom section (legs and boots, lower forty percent of the frame): her viewer-left leg in black pantyhose and boot is rendered in 1.2::retro 16-bit pixel art style::, while her viewer-right leg is rendered in 1.2::cyberpunk glitch, neon mecha style, glowing cyan lines::.

The six art styles merge directly at their boundaries with smooth, borderless transitions while preserving a single coherent character silhouette against a pure white studio background,
sharp outlines, high complexity, year 2026, masterpiece, best quality,
-2::border, frame, grid lines, split screen, comic panels, multiple girls, extra limbs, text, watermark, signature::
```

**NAI5 B（主框写六区画风，1 个角色栏写人物）**

```text
Base Prompt:

1girl, solo, full body, standing, straight on, centered, looking at viewer, simple background, white background,
A single continuous, seamless full-body illustration of the character standing straight in the center from head to toe with a single unbroken silhouette. Her body is visually divided into six borderless art-style zones that transition smoothly into one another without any border lines or grid lines:
In the top-left quarter (viewer-left half of her single face), 1.2::clean anime cel-shading style::.
In the top-right quarter (viewer-right half of her single face), 1.2::3d cg, photorealistic rendering style::.
In the middle-left zone (viewer-left torso and left arm), 1.2::rough pencil sketch, light watercolor style::.
In the middle-right zone (viewer-right torso and right arm), 1.2::bold pop-art comic style, vibrant colors, halftone::.
In the bottom-left zone (viewer-left leg and boot), 1.2::retro 16-bit pixel art style::.
In the bottom-right zone (viewer-right leg and boot), 1.2::cyberpunk glitch, neon mecha style, glowing cyan lines::.
sharp outlines, high complexity, year 2026, masterpiece, best quality,
-2::border, frame, grid lines, split screen, comic panels, multiple girls, text, watermark, signature::
Character 1:

girl, makise kurisu, steins;gate, long reddish-brown hair,
white lab coat, white collared shirt, red necktie, black shorts, black pantyhose, black boots,
standing straight in the center from head to toe, single continuous full-body anatomy,
```

**NAI5 C（主框写整体，6 个角色栏写分区）**

```text
Base Prompt:

1girl, solo, full body, standing, straight on, centered, simple background, white background,
A single continuous, seamless full-body illustration of Makise Kurisu from Steins;Gate standing straight in the center from head to toe with one unified anatomy and unbroken silhouette. Her body is seamlessly divided into six borderless art-style zones (top-left face, top-right face, middle-left torso, middle-right torso, bottom-left leg, bottom-right leg) that blend directly into one another with no borders and no grid lines,
sharp outlines, high complexity, year 2026, masterpiece, best quality,
-2::border, frame, grid lines, split screen, comic panels, multiple girls, extra heads, text, watermark, signature::
Character 1:

girl, makise kurisu, steins;gate, upper-left head and left half of her single face, long reddish-brown hair,
1.2::clean anime cel-shading style::, seamless borderless transition at the center of the face,
Character 2:

girl, makise kurisu, steins;gate, upper-right head and right half of her single face, long reddish-brown hair,
1.2::3d cg, photorealistic rendering style::, seamless borderless transition at the center of the face,
Character 3:

girl, makise kurisu, middle-left torso and left arm, white lab coat, white collared shirt, red necktie,
1.2::rough pencil sketch, light watercolor style::, seamless borderless transition,
Character 4:

girl, makise kurisu, middle-right torso and right arm, white lab coat, white collared shirt, red necktie,
1.2::bold pop-art comic style, vibrant colors, halftone::, seamless borderless transition,
Character 5:

girl, makise kurisu, bottom-left leg, black shorts, black pantyhose, black boots,
1.2::retro 16-bit pixel art style::, seamless borderless transition,
Character 6:

girl, makise kurisu, bottom-right leg, black shorts, black pantyhose, black boots,
1.2::cyberpunk glitch, neon mecha style, glowing cyan lines::, seamless borderless transition,
```

---

### 2. MOSS-Image → Nibbles

MOSS-Image（Qwen3.5-9B 文本编码器）在社区里主要有两路写法：**长自然语言描述（官方 XML 结构化分块与社区编译器的双保险前缀长句）**，以及 **空间布局 JSON（含 `abs_centralized` `yxyx` 与 `abs` `xyxy` 两种 BBox 结构）**。Nibbles 的 TE 吃 MOSS 语义吃得极其丝滑，既可以套个开头直接跑，也能换算成 Nibbles 原生 `0–1000` 行内 `[bbox:...]` 把空间位置死死按住。

#### （1）XML 结构化长描述 / 双保险长句迁移示例

- **XML 结构化长描述**：剥掉 `<aesthetic_blueprint>`、`<lighting_and_atmosphere>` 这类标签外壳，把核心视觉句合并成 2–4 段自然语言，开头补上 Nibbles 声明：
  - *迁移前（MOSS XML 节选）*：
    ```xml
    <aesthetic_blueprint>A tranquil wide-angle 2D anime illustration of an abandoned botanical glasshouse.</aesthetic_blueprint>
    <subject_anatomy_and_expression>A silver-haired girl waters white lilies quietly inside the overgrown greenhouse.</subject_anatomy_and_expression>
    <lighting_and_atmosphere>Bright morning sunbeams pierce through cracked glass roof panes, illuminating suspended dust motes and dewdrops on emerald leaves.</lighting_and_atmosphere>
    ```
- **社区双保险前缀长句**：删掉首部 `(1girl, silver hair, ruined greenhouse, sunbeams:1.35),` 这类圆括号加权块，换上 Nibbles 开头模板，重点短语改用 `[短语::1.25]` 嵌进句子：
  - *迁移后（Nibbles 统一写法）*：
    ```text
    An anime illustration rated as best quality, with high visual complexity, drawn by [@artist1::1.3] and [@artist2::0.8] in 2025. A tranquil wide-angle view shows a silver-haired girl quietly watering white lilies inside an abandoned, vine-overgrown botanical glasshouse.

    [Bright morning sunbeams::1.25] pierce through cracked glass roof panes from above, illuminating suspended dust motes and glistening dewdrops across emerald leaves.
    ```

#### （2）两种 MOSS BBox JSON 结构 → Nibbles 原生 `[bbox:...]` 完整对照示例

换算到 Nibbles 原生 `0–1000` `[bbox:nx1,ny1,nx2,ny2]`（左、上、右、下）时，极其关键的一步是先盯紧原 JSON 的坐标原点与 `x/y` 顺序：

##### 对照示例 A：MOSS 第一种 BBox 结构（`abs_centralized` + `yxyx`）→ Nibbles

以**画布中心为 `(0, 0)`**，且数组顺序为 **`[cy1, cx1, cy2, cx2]`（先纵 `y` 后横 `x`）**。设目标横图 `W = 1536, H = 1024`（半宽 `768`，半高 `512`）：

- **换算公式**：
  - `nx1 = round(1000 * (cx1 + 768) / 1536)`，`ny1 = round(1000 * (cy1 + 512) / 1024)`
  - `nx2 = round(1000 * (cx2 + 768) / 1536)`，`ny2 = round(1000 * (cy2 + 512) / 1024)`
  - *验算示例*：`[-307, -691, 461, -154]` → `cx1=-691, cy1=-307, cx2=-154, cy2=461` → `nx1 = round(1000 * 77 / 1536) = 50`，`ny1 = round(1000 * 205 / 1024) = 200`，`nx2 = round(1000 * 614 / 1536) = 400`，`ny2 = round(1000 * 973 / 1024) = 950` → 得 **`[bbox:50,200,400,950]`**。

- **迁移前（MOSS `abs_centralized` + `yxyx` JSON）**：
  ```json
  {
    "summary": {
      "canvas": "single",
      "caption": "16:9 autumn shrine courtyard at dusk, maple leaves drifting between a stone lantern and a shrine maiden."
    },
    "items": [
      {
        "label": "character",
        "bbox": [-307, -691, 461, -154],
        "palette": ["#FFFFFF", "#C82828", "#1C1C24"],
        "caption": "Shrine maiden with long black hair tied with a white ribbon, wearing a white kosode and red hakama, holding a bamboo broom on the left."
      },
      {
        "label": "object",
        "bbox": [-154, 230, 461, 614],
        "palette": ["#6E7075", "#FFB347"],
        "caption": "Moss-covered stone toro lantern on the right with a warm flickering candle flame inside its carved window."
      }
    ],
    "bbox_coord_space": "abs_centralized",
    "bbox_format": "yxyx"
  }
  ```
- **迁移路线 1（直接保留 JSON 正文，仅加 Nibbles 开头模板与画师权重）**：
  ```text
  一幅由 [@artist1::1.35] and [@artist2::0.8] 于 2025 年绘制的、被评为最佳画质的动漫插画，画面视觉复杂度高。
  {"summary":{"canvas":"single","caption":"16:9 autumn shrine courtyard at dusk, maple leaves drifting between a stone lantern and a shrine maiden."},"items":[{"label":"character","bbox":[-307,-691,461,-154],"palette":["#FFFFFF","#C82828","#1C1C24"],"caption":"Shrine maiden with long black hair tied with a white ribbon, wearing a white kosode and red hakama, holding a bamboo broom on the left."},{"label":"object","bbox":[-154,230,461,614],"palette":["#6E7075","#FFB347"],"caption":"Moss-covered stone toro lantern on the right with a warm flickering candle flame inside its carved window."}],"bbox_coord_space":"abs_centralized","bbox_format":"yxyx"}
  ```
- **迁移路线 2（转换为 Nibbles 原生 `0–1000` 行内 `[bbox:...]`，空间定位更准）**：
  ```text
  An anime illustration rated as best quality, with high visual complexity, drawn by [@artist1::1.35] and [@artist2::0.8] in 2025. A 16:9 autumn shrine courtyard at dusk with [crimson maple leaves drifting through cool twilight air::1.2] between a shrine maiden on the left and a lit stone lantern on the right.

  [bbox:50,200,400,950] Standing on the left side of the stone path, a shrine maiden with long jet-black hair tied with a crisp white ribbon wears a pure white kosode and vivid red hakama, holding a bamboo broom with both hands;

  [bbox:650,350,900,950] Standing on the right side among fallen maple leaves is a weathered moss-gray stone toro lantern, with a [warm flickering amber candle flame::1.25] glowing inside its carved firebox;
  ```

##### 对照示例 B：MOSS 第二种 BBox 结构（`abs` + `xyxy`）→ Nibbles

这种格式直给 `"width"`、`"height"` 和左上角原点的像素 `[px1, py1, px2, py2]`（顺序本就先 `x` 后 `y`，省心到家），分别除以宽高再乘 `1000` 取整即可：

- **换算公式**（以 `W = 1600, H = 1000` 为例）：
  - `[0, 0, 1600, 650]` → `[round(0/1.6), 0, round(1600/1.6), 650]` → **`[bbox:0,0,1000,650]`**
  - `[880, 180, 1440, 960]` → `[round(880/1.6), 180, round(1440/1.6), 960]` → **`[bbox:550,180,900,960]`**
  - `[112, 80, 560, 220]` → `[round(112/1.6), 80, round(560/1.6), 220]` → **`[bbox:70,80,350,220]`**

- **迁移前（MOSS `abs` + `xyxy` JSON）**：
  ```json
  {
    "width": 1600,
    "height": 1000,
    "bbox_coord_space": "abs",
    "bbox_format": "xyxy",
    "summary": {
      "canvas": "single",
      "palette": ["#1B2838 deep sea-blue dusk", "#F4C27F warm lighthouse beam"],
      "caption": "Coastal cliffside poster illustration at twilight looking out over a stormy sea and distant lighthouse."
    },
    "items": [
      {
        "label": "background",
        "bbox": [0, 0, 1600, 650],
        "caption": "Deep slate-blue twilight sky and distant headland where a white lighthouse projects a warm golden beam across the clouds."
      },
      {
        "label": "character",
        "bbox": [880, 180, 1440, 960],
        "caption": "Girl in a yellow waterproof parka standing on the grassy cliff edge on the right, holding her hood against the sea wind."
      },
      {
        "label": "text",
        "bbox": [112, 80, 560, 220],
        "text": "CAPE LIGHT",
        "caption": "Large ivory serif poster title aligned top-left."
      }
    ]
  }
  ```
- **迁移后（Nibbles 原生 `0–1000` 行内 `[bbox:...]` + 融合色板与权重）**：
  ```text
  An anime illustration rated as best quality, with high visual complexity, drawn by [@artist1::1.3] and [@artist2::0.85] in 2025. A 16:10 coastal cliffside poster illustration at twilight dominated by a deep sea-blue dusk palette contrasted against a [warm golden lighthouse beam::1.25].

  [bbox:0,0,1000,650] Expansive slate-blue twilight sky over a churning sea and distant dark headland, where a white coastal lighthouse projects a [bright warm golden light beam::1.25] across the low clouds;

  [bbox:550,180,900,960] Standing on the windblown grassy cliff edge on the right, a girl wearing a [vivid yellow waterproof parka::1.2] holds down her hood with one hand against the strong sea breeze while gazing toward the lighthouse;

  [bbox:70,80,350,220] Superimposed cleanly in the upper-left sky area is a large, wide-tracked ivory serif poster title reading "CAPE LIGHT" on a single horizontal line;
  ```

---

### 3. Anima → Nibbles

Anima 的经典 `Tag + NL` 三层结构天生跟 Nibbles 极其合拍：
- 第一层（固定头与硬标签）：`newest, year 2025, safe, 1girl, solo, character_name, series_name, @artist_name, long_hair, blue_dress, ...`
- 第二层（氛围短语）：`windblown hair, soft petals, melancholic mood, ...`
- 第三层（镜头光影句）：`Frame a medium three-quarter shot... Keep the background... Light the scene with...`

#### 迁移步骤

1. **替换固定头**：删掉开头的 `newest, safe, 1girl, solo`，换上 `An anime illustration rated as best quality, with high visual complexity, year 2025`。
2. **保留 `@artist` 并去下划线**：Anima 本来就用 `@` 前缀，只需把 `@artist_name` 里的下划线改为空格 `@artist name`。
3. **角色标签改自然语言主语**：转纯 NL 时将 `character_name, series_name` 写为 `Character Name from Series Name`。
4. **融合三层正文**：既能保留去下划线后的前两层直接走 `Tag + NL`，也能把外貌服饰并进主语句子，与第三层的 `Frame a ... Keep ... Light ...` 丝滑合成完整自然语言。

#### 完整迁移前后对照

- **迁移前（Anima 原串）**：
  ```text
  newest, year 2025, safe, 1girl, solo, frieren, sousou_no_frieren, @artist_one, @artist_two, white_twintails, pointy_ears, green_eyes, striped_scarf, winter_coat, holding_wooden_staff, snowing, pine_trees, breath_vapor, gentle_expression, Frame a medium shot at eye level on a quiet forest trail at dawn. Keep soft falling snow in the foreground without obscuring her face. Light her profile with pale golden sunrise rim light against cool blue woodland shadows.
  ```
- **迁移后写法一（保留 Anima `Tag + NL` 原正文结构，仅换开头与权重）**：
  ```text
  anime illustration, best quality, high visual complexity, year 2025, [@artist one::1.3], [@artist two::0.8], frieren, sousou no frieren, white twintails, pointy ears, green eyes, striped scarf, winter coat, [holding wooden staff::1.2], snowing, pine trees, breath vapor, gentle expression. Frame a medium shot at eye level on a quiet forest trail at dawn. Keep soft falling snow in the foreground without obscuring her face. Light her profile with [pale golden sunrise rim light::1.2] against cool blue woodland shadows.
  ```
- **迁移后写法二（进阶合成为纯自然语言版）**：
  ```text
  An anime illustration rated as best quality, with high visual complexity, created in year 2025 by [@artist one::1.3] and [@artist two::0.8].

  Frame a medium eye-level shot of Frieren from Sousou no Frieren standing quietly on a snow-covered pine forest trail at dawn. She has long white twintails, pointed elf ears, calm green eyes, and a gentle expression, with faint white breath vapor rising in the cold air. She wears a thick winter coat wrapped with a striped scarf and holds a [wooden staff::1.2] upright beside her.

  Keep soft falling snowflakes drifting across the foreground without obscuring her face, and light her hair edges and coat shoulders with [pale golden sunrise rim light::1.2] against cool slate-blue woodland shadows.
  ```

---

### 4. 光辉系（Illustrious / NoobAI-XL 等 Danbooru 标签系）→ Nibbles

光辉系老串最扎眼的特征就是一长串同义质量咒语、全下划线标签、`(tag:1.2)` 圆括号权重以及四五十个零散名词平铺。给它减减负，迁过来立马极其清爽：

#### 迁移步骤

1. **收敛质量前缀**：把 `masterpiece, best quality, amazing quality, very aesthetic, absurdres, newest, ultra-detailed, 8k` 一刀收口为 `anime illustration, best quality, high visual complexity, year 2025`（极简背景换 `low visual complexity`）。
2. **画师前缀改 `@`**：`artist:name_a, (artist:name_b:0.8)` 改为 `by @name a and [@name b::0.8]`（或后置独立一行）。
3. **圆括号改方括号双冒号**：`(floating_hair:1.25)` 改为 `[floating hair::1.25]`；原本权重只有 `1.05 – 1.1` 的普通外貌词直接写原词。
4. **清冲突词、下划线改空格**：清掉自相矛盾的词（如同时写 `day` 和 `night`），全部 `_` 换空格。
5. **按需整合成句**：留作纯 Tag 就能跑；想让动作和空间层次更稳，把外貌服饰和环境光线分别整合成自然语言段落。

#### 完整迁移前后对照

- **迁移前（光辉系原串）**：
  ```text
  masterpiece, best quality, amazing quality, very aesthetic, absurdres, newest, year 2024, artist:artist_one, (artist:artist_two:0.75), 1girl, solo, hoshino_(blue_archive), ahoge, pink_hair, long_hair, heterochromia, blue_eye, orange_eye, halo, white_shirt, blue_cardigan, pleated_skirt, shotgun, holding_weapon, yawning, sleepy, rooftop, chain-link_fence, blue_sky, cumulus, lens_flare, (backlighting:1.25), cowboy_shot, dutch_angle
  ```
- **迁移后写法一（保留原纯 Tag 习惯照常使用，仅换开头模板与 `[tag::weight]`）**：
  ```text
  anime illustration, best quality, high visual complexity, year 2024, @artist1, [@artist2::0.75], 1girl, solo, hoshino (blue archive), ahoge, pink hair, long hair, [heterochromia, blue eye, orange eye::1.2], halo, white shirt, blue cardigan, pleated skirt, [shotgun, holding weapon::1.2], yawning, sleepy, rooftop, chain-link fence, blue sky, cumulus, lens flare, [backlighting::1.25], cowboy shot, dutch angle
  ```
- **迁移后写法二（进阶整合成句，强化空间与动作稳定性）**：
  ```text
  An anime illustration rated as best quality, with high visual complexity, in year 2025, drawn by @artist1 and [@artist2::0.75].

  Framed in a slightly tilted Dutch-angle cowboy shot on a bright school rooftop, Takanashi Hoshino from Blue Archive stands lazily beside a metal chain-link fence with a pink halo floating above her long pink hair and signature ahoge. Showing [heterochromia with one blue eye and one orange eye::1.2], she yawns sleepily while resting a [tactical shotgun::1.2] casually against her shoulder, dressed in an open blue cardigan over a white collared shirt and dark pleated skirt.

  Behind the fence, towering white cumulus clouds fill a vivid summer blue sky, with strong [backlighting::1.25] and a soft lens flare illuminating her wind-stirred hair strands and shoulder outline.
  ```

---

## 七、常见出图问题与提示词调优排查

参考图拐来原人物、多图换人连背景一起换、分区画风糊成一种等问题，先看第五章第 7 节。文生图出图跑偏时，别急着乱拧采样参数——绝大多数毛病动动提示词就能极其利索地治好：

| 常见现象 | 原因定位 | 提示词修改办法 |
| --- | --- | --- |
| **写了 `[text::weight]` 没变色、不起效，或写了 `[hat::-0.8]` 压不掉物品** | ① 当前本地节点未适配前端方括号解析，或误用了圆括号 / 单冒号 / 全角符号；<br>② `[hat::-0.8]` 负权重语法当前暂不起效 | 在支持解析的前端确认使用英文半角正数 **`[目标文本::1.3]`** 且文字变色（未适配前端则去方括号）；弱化保留用 `[hat::0.6]`，彻底排斥先删正面词再按需单补入 **`Negative Prompt`** |
| **画面质感粗糙、人体崩坏或像随手涂鸦** | 提示词短得过分（如只写了 `1girl, solo` 加几个词），或漏了开头质量约定 | 开头补齐 `An anime illustration rated as best quality`，正文写足发型、服饰层次、具体动作、景别机位与主光方向 |
| **双人同框时发色、瞳色或衣服互相串位** | 两人的特征词搅在同一段里，模型分不清谁是谁 | ① 自然语言分两段，分别以「在画面左侧……」「在画面右侧……」起头锁死各自特征；<br>② 直接开两个互不重叠的 `[bbox:x1,y1,x2,y2]` 左右隔离 |
| **想要干净立绘，背景却塞满杂物** | 误挂了 `high visual complexity`，或没交代背景是什么 | 开头换 **`best quality` + `low visual complexity`**，首句明确写 `standing against a clean pure white background` |
| **写了 `high visual complexity`，背景却依旧空洞糊成一团** | 只开了复杂度开关，正文却一个景物都没写 | 复杂度词不凭空造物；正文按「前景 → 中景 → 远景」老实补出 3–5 个具体物件 |
| **塞了多位画师后画风平庸、线条发脏** | 画师堆太多（8–10 个平铺）或平涂硬撞重厚涂互相抵消 | 精简到 **2–5 位互补画师**，用 `[@artist1::1.3]` + `[@artist2::0.75]` 拉开主次 |
| **长正文前置画师串后，脸型和勾线变淡** | 正文篇幅长，后段渲染描述冲淡了开头画师倾向 | 清理冲突的渲染词，将全局画师串整行挪到正文末尾（后置写法），固定种子对照成图 |
| **挂了特色/平涂画师串，跑出来却变成商业厚涂均值脸（提示词肘击画风）** | 常驻 `high visual complexity`、开了思考模式自动扩写，或正文堆满体积雾、边缘炫光、细腻织物等重度厚涂词 | 关闭前端思考模式（`Thinking Mode: Off`），去掉 `high visual complexity` 与所有笔触/上色流派词，光线只写客观几何方位（如 `backlighting`、`sunlight from upper left`），把渲染权完全交回画师串 |
| **写了 `upper body` / `portrait` 半身或特写，镜头却总被拉远成全身图** | 嘴馋写到了半身裁切线以下的短裙、裤子、丝袜或鞋靴 | 严守景别裁切线：半身像与特写彻底删光画面看不见的下装、腿部和鞋袜 |
| **角色换装失败，总是强行画出官方原版衣服或帽子** | 残留了原版制服词，或该角色原皮配件伴生惯性极其顽固 | 保留角色、作品名与先天特征（发色、瞳色、光环/兽耳），官方皮改用 `character (costume) (series)`；同人私服删净原版制服词，用 `[新服装款式::1.25]` 提权，顽固原版帽型或武器再单补入 **`Negative Prompt`** |
| **画内文字缺笔少画、拼写错乱、不出字或跑到人物脸上** | 负面栏漏删 `text`（或 `speech bubble`）、连写了 `reading text "..."`、要求直出简繁中文长句，或未留干净落点 | 先删掉 `Negative Prompt` 里的 `text`；**画内出字优先选英文或日文**（提示词仍可用中文），Tag 段用 `text "原文"`、自然语言用 `reading "原文"`，配合独立 `[bbox:...]` 避开面部 |
| **画面角落莫名出现伪签名或乱码水印** | 画师自带签名习惯，或在正面误写 `free of text / 无水印` 引发注意力反向激活 | **正面绝不提任何 `text / signature / watermark`**（只写干净背景与留白）；默认负面兜不住时再单补 `signature` 或 `watermark`（需要保留标题时别顺手塞 `text`） |

---
name: nibbles-prompt-writer
description: 将用户的中文、日文或英文画面构想、参考图、图像编辑需求或已有提示词（NovelAI v3/v4/V5、MOSS-Image、Anima、Illustrious/NoobAI-XL 光辉系）编写或迁移为 NIBBLEs EP11（Noob2 / Noob2-EP11 / NB2 / Nibiru）模型专用的提示词。支持纯自然语言、Tag + NL 混合、模块化特征解耦与纯去下划线 Danbooru Tag，严格执行 Nibbles 开头媒介与画质复杂度约定、@artist 空格画师格式、[text::weight] 正数双冒号方括号权重、[bbox:x1,y1,x2,y2]（0–1000）空间粗定位、画内 text "..." / reading "..." 出字语法，以及 Nibiru Edit 单/多图编辑与分区画师串写法。允许编写 NSFW 提示词，所有最终提示词输出一律使用 Markdown 代码块包裹以便一键复制。
---

# NIBBLEs EP11（Noob2-EP11）提示词编写与多模型迁移器

完整 1391 行原版手册与全部进阶长示例已保存在 [nibbles-ep11-full-guide.md](./references/nibbles-ep11-full-guide.md)，遇到极端复杂场景（如单人六区跨画风、四图三人 Edit 配对、MOSS JSON 逐项换算对照）时可按章节查阅。

---

## 一、核心语法五大铁律

### 1. 开头约定段（媒介 + 画质 + 可选复杂度 + 可选年份）
- **媒介声明**：
  - 二次元插画：英文用 `An anime illustration rated as best quality...` 或词条式 `anime illustration, best quality...`；中文用 `一幅被评为最佳画质的动漫插画……`（黑白漫画、90年代复古赛璐璐、透明水彩等细分质感直接在首句点明）。
  - 写实摄影：**严禁保留 `anime illustration`**，直接以 `A candid color photograph`、`A direct-flash documentary color photograph`、`一幅写实风格电影摄影作品` 等起头。
- **画质与视觉复杂度（两根独立控制杆，各最多选一词放开头，清掉旧咒语）**：
  - **画质**：日常默认只写一个 `best quality`（或 `good quality`），**彻底删掉** `masterpiece, amazing quality, very/top aesthetic, score_9, absurdres, ultra-detailed, 8k` 等旧平台堆叠词。
  - **视觉复杂度**（固定带 `visual`）：仅 **`high visual complexity`**（大插画/群像/密集景物，正文仍须写出具体前中远景物件）与 **`low visual complexity`**（纯白底角色立绘/极简海报/大留白，配合 `against a clean pure white background`）两档；中等常规画面或挂特色平涂画师串时**直接省略复杂度词**。
- **年份标识（按需）**：现代精致光影配 `year 2025` / `year 2026`（中文 `于 2025 年绘制`）；复古动画质感配 `year 1995` / `in 2002`；无年代要求直接省略。

### 2. 画师格式（`@artist name`）与画风保护三铁律
- **强制 `@` 前缀 + 空格去下划线**：所有画师统一写作 `@artist name`（自然语言中可用 `drawn by @artist one and @artist two`），**绝对禁止保留下划线 `_` 或 `artist:` 前缀**；带消歧圆括号直接保留原括号写作 `@artist one (alias)`，不加反斜杠 `\`。
- **严禁误塞占位符**：教程中的 `@artist1`、`@artist2` 仅为格式占位符！**用户未指定画师且未要求保留画师槽位时，直接省略画师项**，绝不把 `@artist1` 写进成品提示词里坑害出图。
- **位置与混搭甜点**：全局画师串可放开头约定段，也可**独立成行置顶或置底**（长正文极其推荐后置独立行，严禁首尾重复写两遍）；混搭控制在 **2–6 位**，用正数权重拉开主次（如 `drawn by [@artist one::1.35] and [@artist two::0.8] and [@artist three::0.55]`）。
- **防提示词「肘击」画师画风**：已挂高辨识度/平涂/水彩画师串时：① 省掉 `high visual complexity`；② 正文不写上色流派词与重度厚涂精修词（如体积尘埃、次表面散射等），光线只写客观几何方向（`backlighting`, `sunlight from upper left`）；③ 提醒用户关闭前端 `Thinking Mode: Off`。

### 3. 正数方括号权重（`[text::weight]`）与负面提示词纪律
- **唯一原生加权语法**：使用**英文半角方括号 + 双冒号 + 正数**，即 **`[目标文本::权重]`**（可套单标签、画师或中英日句子局部短语，如 `[from below::1.25]`、`[凝结水珠的透明雨伞::1.25]`）。**严禁使用**传统圆括号 `(tag:1.3)`、单冒号 `[tag:1.3]`、NAI 花括号 `{{{tag}}}` 或前置 `1.3::tag::`。
- **稀疏点穴与数值阶梯**：全篇克制点穴 **0–5 处**核心视角、主副画师或易漏特征，切忌满屏加括号：
  - `0.40 – 0.75`：轻度点缀/弱化副画师或材质肌理；
  - `0.80 – 0.95`：温和收敛略抢戏元素；
  - `1.10 – 1.35`：**主力黄金强化区间**（主画师、特殊机位、关键服饰/交互特征）；
  - `1.40 – 1.80`：强主导（死保极端透视或易吞没元素）；常规勿超 `1.80`（绝对上限 `2.5`）。
- **负权重与负面提示词（`Negative Prompt`）**：`[hat::-0.8]` 负权重当前不生效。**正面提示词严禁写否定排斥句**（如 `no text`、`free of watermark`、`without hat`，极易触发注意力反向激活招魂！）；日常负面提示词保持官方默认即可，仅在实测反复冒出特定顽固元素（如换装残留原版 `peaked cap` 或角落 `signature`）时才精准单补该词入负面框。

### 4. `0–1000` 归一化 BBox 空间粗定位（按需启用）
- 多人同框防串色、复杂景深分层、多格漫画或精准排版海报文字时启用，语法固定为：
  `[bbox:x1,y1,x2,y2] 该框内的局部画面描述;`
- **坐标规则**：画布左上角 `(0,0)`，右下角 `(1000,1000)`，整数顺序固定为 **`[左 x1, 上 y1, 右 x2, 下 y2]`**（`x1 < x2`, `y1 < y2`），每段末尾加英文分号 `;`。先定死画幅比例（常用横图 `1536×896`、竖图 `896×1536`、方图 `1280×1280`）再划框。
- **叠框顺序与防串铁律**：按 **全局说明段 → 远景框 → 中景框 → 主体人物框 → 局部道具/文字气泡框** 由远及近书写；双人左右分框（如左 `[bbox:60,140,470,980]` / 右 `[bbox:530,140,940,980]`）时**左框绝不提右框角色的颜色词，反之亦然**；多格漫画留出 `4%`（约 `480–520`）格沟，跨格同一角色必须在新框重复 2–3 个核心外观锚点。

### 5. 画内文字渲染（`text "..."` / `reading "..."`）
- **语种边界**：提示词本身可用中/日/英任意语言，但**要求印在画面上的引号原文优先用英文/数字（最稳）或日文假名/短汉字（较好）**；简繁中文极易出伪汉字，除非用户强行指定 1–2 个极简大字，否则优先用英/日原文或留空气泡。
- **标准触发写法**：
  - Tag 段：`english text`（或 `japanese text`）+ 载体词 + **`[text "具体原文"::1.25]`**；
  - 自然语言句：写明载体材质、位置、字体颜色、横竖排 + **`reading "具体原文"`**（或 `文字原文为「...」`；**绝对禁止连写成 `reading text "..."`**，否则会把单词 `text` 一起印出来！）；
  - 多处文字排版：给每处文字单开独立 `[bbox:...]` 框；漫画严格区分对白气泡（`speech bubble ... reading "..."`）、旁白方框（`caption box`）与开放式拟声词（`free-standing bold handwritten manga sound effect text "..."`，严禁混入 `speech bubble`）。
  - **必做协同**：凡有字画面，提醒用户从 `Negative Prompt` 中删掉 `text`（有气泡则一并删掉 `speech bubble`）。

---

## 二、角色格式、景别纪律与实战纯净规范

1. **角色命名语境分离**：
   - **自然语言句中**：英文写 `Character Name from Series Name`（如 `Makise Kurisu from Steins;Gate`），中文写 `《所属作品》中的角色名`。
   - **Danbooru 词条行中**：写去下划线的 `character (series)`（官方实装皮肤写 `character (costume) (series)`，如 `sorasaki hina (dress) (blue archive)`）。
   - **自定义同人换装**：**绝不删角色名、作品名与先天外貌特征（发色、瞳色、光环、兽耳、呆毛）**，彻底删净原版制服词并给 `[新服装款式::1.25]` 提权。
2. **严守景别裁切线 & 拒绝无意义“部位报菜名”**：
   - 写头像（`portrait`）、特写（`close-up`）或半身像（`upper body`）时，**裁切线以下的裙裤、丝袜、腿脚鞋靴一概不写**，防止模型为了画鞋把镜头强行拉远成全身图。
   - **禁止机械罗列无特殊动作的常规身体部位清单**；手部交互与多人接触直接用简单客观的动作句写清左右手各自的物理落点（如谁的哪只手握着什么、贴在哪里）。
3. **NSFW、年龄与身材纯净纪律**：
   - 允许编写 NSFW 提示词（NSFW 显露私处场景可加 `uncensored`，参考图有打码时默认自动去码，绝不写 `mosaic censoring`）。
   - 所有角色默认为成年人，**严禁擅自添加 `adult`、`woman`、`women`、`mature` 等会导致二次元五官写实老化的词**（自然语言中未指定角色名时统一用干净的 `a girl / the girl`、`a boy / his`）。
   - **用户未提身材时默认不擅自锁死夸张胸围/胖瘦体型**（并避开非必要的隐形扩胸词）；仅在用户明确指定身材或要求完整复刻参考图特定身材时才精准写出。
   - **拒绝极简空洞词串**：避免只写寥寥几个泛化词，确保画面锚点充足（纯文字构想未指定角色外貌/背景但需保画质时，用简洁背景声明如 `low visual complexity` + 纯色/虚化背景，并把姿势、重心、手部接触与表情细节写实）。

---

## 三、主流编写结构模板（按任务灵活选用）

### 模式 1：纯自然语言五步法（适合强空间遮挡、光影叙事或直接自然语言请求）
按 **① 开头约定 → ② 景别机位与画布站位 → ③ 人物外观与客观基础动作（核心特征套 `[短语::1.2]`） → ④ 前中远景层次（或简洁背景声明） → ⑤ 主光方向与色调（及可选后置画师行）** 推进，中/英/日均可。

### 模式 2：`Tag + NL` 模块化特征解耦结构（高频换装/换画风/复刻首选）
将画师、全局镜头环境、角色先天外貌、裁切线内服装、纯客观空间动作物理拆行（动作段只用代词写站位与肢体交互，不啰嗦复读前面写过的发色衣服）：
```text
anime illustration, best quality, 1girl, solo, [cowboy shot::1.15], [dutch angle::1.2], from below, indoors, dim bedroom, warm sidelight.

character (series), long silver hair, blunt bangs, red eyes, half-closed eyes, blush, looking at viewer.
white oversized shirt, unbuttoned collar, bare legs.

Kneeling on the bed in the center foreground, she leans her upper body slightly forward, gripping the hem of her shirt with her left hand while reaching her right hand out toward the camera.
```
*（用户有私有画师串时单独置顶或置底加一行 `@artist one, [@artist two::0.8]`；单段紧凑 `Tag + NL` 亦可将去下划线 Tag 串与客观动作短句用空行或句号连接。）*

### 模式 3：纯去下划线 Danbooru Tag 格式（用户明确要求纯 Tag 时使用）
`anime illustration, best quality`（按需加复杂度与年份）起手 → 全部 `_` 改空格 → 关键项用 `[tag::1.25]` 加权 → 按「人数角色 → 外貌表情 → 服装配饰 → 肢体动作 → 场景景别光线」排布。

### 模式 4：图像编辑（`Nibiru Edit`）与分区画师串
- **单图 Edit**：省掉画师与质量开头，直接写明「把什么改成什么 + 新材质高光/受光面细节 + **明确锁定完全保持不变的五官/姿势/背景项**」。
- **多图 Edit**：严格按槽位图号写明职责（如「以图1为底图保留构图与动作，把人物替换为图2的角色，脸型发型与服装取自图2，成图只出现一人」；纯线稿结尾锁死 `Leave the shapes unfilled. No grayscale shading or screentone.`）。
- **分区画师串**：全局只写人数、连续轮廓与公共互动（**绝不挂全局画师**），在各 `[bbox:x1,y1,x2,y2]` 框内就近指定对应人物/区域的 `@artist` 与媒介画法（详见参考手册第五章第 6 节）。

---

## 四、多模型迁移速查表（NAI / MOSS / Anima / 光辉系 → Nibbles）

当用户贴入其他模型的旧提示词要求转成 Nibbles / Noob2 格式时，按以下规则精准清洗转换：

| 来源模型 / 原语法 | Nibbles 目标转换规则 |
| --- | --- |
| **NAI 画师与下划线**：`artist:foo_bar`、`long_hair` | 全部 `_` 改空格；画师去掉 `artist:` 统一改 `@foo bar`（保留消歧圆括号 `@foo (bar)`） |
| **NAI / SD 权重**：`1.4::tag::`、`{{{tag}}}`、`(tag:1.3)` | 统一改为英文半角正数方括号 **`[tag::1.25]`**（原 `>2.0` 大权重回调至 `1.25–1.5`；`1::tag::` 直接写原词） |
| **NAI 降权与内联负权**：`[[tag]]`、`-1.5::censored::` | 弱化保留改 `[tag::0.85]`；`-数值::词::` 直接从正面彻底删净（正面绝不改写成否定词，必要时单独提醒放入负面栏） |
| **NAI V5 质量/复杂度/文字**：`top aesthetic, ultra complexity`、`Text: XXX` | 质量只留一个 `best quality`；`medium complexity` 省略，`high/ultra` 改 `high visual complexity`；`Text: XXX` 改为具体载体描述 + `reading "XXX"` |
| **NAI 多角色栏 `char1 / Character 1` 或管道符 `\|`** | 先数真实人数：**多人同框**转为各自独立的 `[bbox:x1,y1,x2,y2] 角色描述;`（或明确左右分段隔离）；**同一人多区画风**必须合并为单一角色主体再按部位分 `[bbox:...]` |
| **MOSS-Image XML / 双保险前缀** | 剥掉 `<aesthetic_blueprint>` 等 XML 标签壳与首部 `(tag:1.35)` 圆括号块，融合为自然语言段落并冠以 Nibbles 开头约定，重点短语嵌 `[短语::1.25]` |
| **MOSS JSON（`abs_centralized` + `yxyx`，中心原点 `[cy1,cx1,cy2,cx2]`）** | 注意原数组**先 `y` 后 `x`**！按画布 `W × H` 换算为 Nibbles 原生 `[bbox:nx1,ny1,nx2,ny2]`：<br>`nx = round(1000 * (cx + W/2) / W)`，`ny = round(1000 * (cy + H/2) / H)` |
| **MOSS JSON（`abs` + `xyxy`，左上原点 `[px1,py1,px2,py2]`）** | 直接除以宽高乘 `1000` 取整：`nx = round(1000 * px / W)`，`ny = round(1000 * py / H)`，转为行内 `[bbox:nx1,ny1,nx2,ny2] 描述;` |
| **Anima 三层 `Tag + NL`** | 删掉开头 `newest, safe`，换成 Nibbles 开头约定；`@artist_name` 下划线改空格；保留去下划线 `Tag + NL` 或合成为完整自然语言段落，关键项改 `[text::1.2]` |
| **光辉系（Illustrious / NoobAI-XL）** | 一长串质量词收口为 `anime illustration, best quality`（按需加复杂度与年份）；`artist:xxx` 改 `@xxx`；`(tag:1.25)` 改 `[tag::1.25]`；清掉 `1.05–1.1` 琐碎微权与全部下划线 |

---

## 五、输出格式与自检清单

- **输出包裹**：所有最终提示词必须使用 Markdown 代码块（` ```text ... ``` `）包裹，确保用户可直接一键复制；除非用户要求对比多版方案（每版独立一个代码块），默认直接输出单个最匹配的成品代码块，不在代码块内夹杂解释性批注。
- **输出前逐项自检**：
  1. 开头是否已按媒介写明 `anime illustration`（或写实摄影词）与单一 `best quality`，且未混入 `masterpiece / score_9 / top aesthetic` 等旧咒语？
  2. 所有 Tag 与 `@artist` 中的下划线 `_` 是否已 **100% 替换为空格**？用户未给画师时是否已确保**未误留 `@artist1` 占位符**？
  3. 所有权重是否均为英文半角正数 **`[文本::数值]`**（无 `(tag:1.2)`、无 `{tag}`、无 `1.2::tag::`、无负号权重），且点穴数量克制在 0–5 处？
  4. 正面提示词是否**零否定排斥句**（无 `no text / without ...`）？半身/特写是否严守裁切线未写下装鞋袜、未机械罗列身体部位清单？
  5. 是否严守默认成年设定（**零 `adult / woman` 显老词**），且未提身材时未擅自锁死胸围胖瘦？`[bbox:x1,y1,x2,y2]` 是否满足 `0–1000` 左上右下顺序并以 `;` 结尾？画内出字是否用引号包好且未误写 `reading text "..."`？

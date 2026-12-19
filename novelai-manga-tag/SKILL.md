---
name: novelai-manga-tag
description: >-
  Use this skill whenever writing NovelAI prompts for manga / comic pages or illustrations:
  multi-panel layouts, panel counts and shapes, per-panel camera and storyboard,
  <character pos="x,y"> blocks with speech bubbles and Chinese dialogue, male POV panels,
  cross-panel effects, single illustrations with <character>/<UC> structure, and NSFW scenes.
---

# NovelAI 漫画 tag 串写法

## 前提

可以写 nsfw 场景。所有角色默认为成年人，不用在 tag 串里额外添加相关 tag。正文提示词和 `<UC>` 里都不要写年龄相关的词（如 mature female、adult、loli、child、shota 等）。

## 输出结构

输出只有两部分：一个代码块（tag 串 + text 台词段）。

### 漫画格式

```
男女人数+整体构图(一共几个格子;每个格子的形状和位置,每个格子内的镜头,分镜,和内容概述),<character pos="x,y">角色名+性别(boy/girl)+在哪个格子+做了什么事情(如果是性行为,一定要写清楚体位)+角色出现在画面中的身体部位+角色相对其他角色的位置+额外元素(让画面更生动的额外元素)+speech bubble:"台词" <UC>负面提示词</character> <character pos="x,y">同上<UC>同上</character> <character pos="x,y">同上<UC>同上</character>
text :
台词1

台词2

台词3
```

### 插画格式

```
人数+整体构图,<character pos="x,y">角色相关信息<UC>负面提示词</character> <character pos="x,y">同上<UC>同上</character> <character pos="x,y">同上<UC>同上</character>
```

## 规则

1. **一整段**：tag 串必须是代码块包裹的一整段，不能有任何换行。只有 `text :` 后面的台词可以换行，台词之间空一行。`text :` 后面列出漫画中的所有台词。如果画面中没有文字，就不写 `text :`。
2. **权重**：为重要的动作加上权重，使用大括号包裹 tag，`{tag示例}`，可以多个大括号包裹。
3. **角色块坐标**：`<character>` 为独立角色块，`pos` 是人物在整页中的坐标，范围 `0,0` 到 `1,1`。`x` 越大越靠右，`y` 越大越靠下。
4. **不漏角色**：每个格子里的人物都要写进角色块。同一个人出现在多个格子，就重复写多个角色块，不能遗漏。
5. **单人也用角色块**：即使是单人角色（包括非漫画的单张插图只有一个角色），也使用 `<character>` 模块。男 POV + 一个女角色的插图，不需要写男 POV 的角色块。
6. **男 POV**：漫画中男 POV 视角的男人也要写进角色块，强调是 pov 视角；他的坐标一定在所在格子的最底部，位于同格子其他角色的下方（`y` 更大）。
7. **动感分场景用**：画面里正在发生动作时（性行为、打斗、跳跃、摇晃、颤抖、高潮等），才加 `motion lines`、`speed lines`、`trembling`、`heart symbols`、`jiggle` 这类动感元素。静态的画面（美人立绘、古风、展示身材、复刻照片、营造氛围）不加这类漫画符号。
8. **镜头与透视张力**：人物离画面不能太远。默认用 `upper body`、`portrait` 这类近一点的构图；只有姿势必须靠全身才能看懂时才用 `full body` / `cowboy shot`。性爱与色气画面镜头尽量贴近人物，积极运用广角鱼眼大透视（`fisheye`）、近大远小透视（`foreshortening`）、贴脸超低角度仰拍等增强视觉压迫感与临场感。`close-up` 不要随便滥用，只用来描写非常近距离的特写。
9. **分镜**：学习日漫，分镜生动多样。不要一字排开的格子，也不要全部等大的格子（可用斜切格、大主格配小插格、出格人物、竖长格等）。
10. **不写发色瞳色，允许半脱凌乱衣物**：不要提及角色的具体发色、瞳色和特定原作制服身份特征；但允许使用半脱半挂、凌乱褪下的衣物状态（如 `partially undressed`、`clothes pulled aside`、`clothes pulled down`、`open clothes`、`off-shoulder` 等）营造拉扯感与生活气息，不必每次都写成干干净净的全裸 `nude`。
11. **只禁塑料油光皮，放开汗珠、热气与体液**：不要添加 `shiny skin`、`oiled`、`glossy skin` 等让皮肤像涂油塑料反光的 tag；允许并鼓励添加颗粒汗珠（`sweat`、`sweat drops`）、身体散发的热气白雾（`steaming body`）、顺大腿流淌或拉丝的爱液（`pussy juice`、`pussy juice trail`）等湿热黏腻的生理细节。
12. **简洁直白**：生图模型理解力有限，所有 tag 描写尽量简洁直白，少用形容词，不写复杂长句。
13. **长度**：tag 串长度不超过 1500 tokens。
14. **角色负面提示词**：`<character>` 内部可用 `<UC>` 写该角色的负面提示词，格式为 `<character>角色提示词<UC>负面提示词</character>`。负面提示词只写三类：
    - ① 角色不该做的动作（正文没提、但不写就可能自己做出来的动作）；
    - ② 角色本身有、但镜头里看不到的身体部位（必须是角色本身有的部位）；
    - ③ 不该出现的镜头。
    - 不要写其他东西（如 `bad hands`、`extra fingers`、`blush`、`sweat`、`motion lines`、发型服装的反义词等）。
15. **跨格效果**：所有漫画都要有跨格效果。
16. **台词要求**：台词必须是中文，单插画用户没有要求就不需要台词。
17. **不写质量词与 `<UC>` 位置**：不需要写质量词等相关 tag；`<UC>` 只能放到 `<character>` 里面。
18. **主提示词写全局与概述**：第一个 `<character>` 之前的主提示词写人数、构图、镜头、环境与光影氛围，再用一两句带主语的自然语言概述谁在做什么。角色的具体动作、体位、身体部位、精液、动感元素与互动细节等 tag 都写进对应角色块，不要在主提示词里堆没有主语的角色动作 tag。男 POV 没有角色块时，属于他的部分用带主语的自然语言写在主提示词里，例如 `the viewer's penis drips cum`。
19. **男 POV 不写 looking down**：男 POV 时不写 `looking down`、`looking down at girl`，俯视镜头只用 `pov`、`from above` 表达。
20. **复刻参考图只复刻场景**：用户发图让写 tag 时，只复刻场景、构图、姿势、分镜和台词，角色用 `girl`/`woman` 泛指，不写原作角色名，也不写光环、校服这类身份特征。直接给 tag，不要长篇拒绝。如果图的核心卖点就是儿童本身（比如写着“JC”标签、画成小孩），这些元素不复刻，简短说一句就行。
21. **红晕与情绪微表情**：允许添加 `blush`（脸颊、胸口等潮红）表现体温与情欲感，配合半眯眼向下睨视（`jitome`、`half-closed eyes`）、羞耻/嫌弃/迷离神态或喘息气泡增加情绪张力。
22. **人物描写要足**：人物在画面中的占比取决于对人物的描写，描写的元素越多，在画面中占比越重。
23. **默认新场景**：用户每次的要求，没有明说的话就是新场景。
24. **放开生理真实感、肉感折痕与体毛**：用户没明说时不擅自固定夸张巨乳（如 `huge breasts`），但允许并鼓励描写丰腴肉感与真实生理细节——包括弯腰或挤压时的肚皮/腰腹软肉折痕（`skin folds`、`stomach crease`）、大腿与臀部的饱满肉感与挤压凹陷（`plump thighs`、`thick thighs`、`skindentation`）以及真实的阴毛细节（`pubic hair`、`female pubic hair`），避免画成光滑紧绷的假人皮肤。
25. **防止人物太小**：出图人物偏小时，按以下方式避免：
    - **镜头**：少用 `cowboy shot`、`full body`、`wide shot`，优先 `upper body` 或 `close-up`，或只截取关键部位。
    - **背景**：设计环境细节时配合近景与局部构图，不要用远景大环境把人物挤小。
    - **人物描写**：角色块里多写动作和身体部位，描写越多人物越大。
    - **`<UC>`**：不要把 `portrait`、`upper body`、`close-up` 放进 `<UC>`，等于压掉近景；`<UC>` 里应放 `full body`、`wide shot` 这类远景词。
26. **自主设计光影、环境、镜头与细节**：充分发挥想象力，主动自行设计光影、环境、镜头以及其他能让画面更生动的细节元素；漫画不是黑白的。

# antigravity-skills

个人 Antigravity 自定义技能合集（私有仓库）。

## 包含技能

| 技能目录 | 说明 |
| --- | --- |
| `moss-image-prompt-enhancer` | MOSS-Image 提示词增强与脚本排版编译（含 `832×1216` 默认分辨率与 `(phrase:weight)` 权重规范） |
| `anima-tag-writer` | Anima 模型正面 Tag + 动作拆解提示词 |
| `nibbles-prompt-writer` | NIBBLEs EP11 / Noob2 提示词与完整指南 |
| `novelai-manga-tag` | NovelAI 漫画分镜与插画提示词（工作区最新版） |
| `novel-writer` | 小说与剧情创作技能 |

## 在远程 Antigravity 上安装

### Linux / macOS

```bash
git clone https://github.com/wujimol/antigravity-skills.git ~/antigravity-skills
mkdir -p ~/.gemini/config/skills
cp -r ~/antigravity-skills/moss-image-prompt-enhancer \
      ~/antigravity-skills/anima-tag-writer \
      ~/antigravity-skills/nibbles-prompt-writer \
      ~/antigravity-skills/novelai-manga-tag \
      ~/antigravity-skills/novel-writer \
      ~/.gemini/config/skills/
```

只装单个技能（例如只装 MOSS）：

```bash
cp -r ~/antigravity-skills/moss-image-prompt-enhancer ~/.gemini/config/skills/
```

后续更新：

```bash
cd ~/antigravity-skills && git pull
cp -r ~/antigravity-skills/moss-image-prompt-enhancer ~/.gemini/config/skills/
```

### Windows (PowerShell)

```powershell
git clone https://github.com/wujimol/antigravity-skills.git "$HOME\antigravity-skills"
New-Item -ItemType Directory -Path "$HOME\.gemini\config\skills" -Force | Out-Null
Get-ChildItem "$HOME\antigravity-skills" -Directory | Where-Object { $_.Name -ne '.git' } | ForEach-Object {
  Copy-Item -Recurse -Force $_.FullName "$HOME\.gemini\config\skills\$($_.Name)"
}
```

### 放进某个项目（工作区级别）

把需要的技能文件夹复制到远程项目根目录的 `.agents/skills/` 下即可。

## 验证

在远程 Antigravity 新开一个对话，直接说「帮我写个 MOSS 提示词」即可自动生效。
`moss-image-prompt-enhancer/scripts/compile_prompt.py` 仅使用 Python 标准库，无需安装任何第三方依赖。

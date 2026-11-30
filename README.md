<p align="center">
  <img src="./assets/cover.jpg" alt="GPT Whisperer Cover" width="100%" />
</p>

<h1 align="center">GPT Whisperer · 用“AI话”教 GPT 工作</h1>

<p align="center">
  <strong>把人类大白话编译成大模型原生控制语言，彻底治好 GPT 的讨好症、端水病、AI 味、翻译腔、静默脑补与偷懒省略。</strong>
</p>

<p align="center">
  <a href="#快速安装">快速安装</a> ·
  <a href="#包含内容">包含内容</a> ·
  <a href="#内置快捷口令">内置快捷口令</a> ·
  <a href="./skills/gpt-whisperer/examples/before-after-showcase.md">实战前后对比</a>
</p>

---

## 为什么做这个项目？

市面上大多数“提示词技巧”还停留在 2023 年的催眠套话（“你是一个 20 年经验的顶级专家，请深呼吸，一步步思考……”）。对现代 GPT（尤其是推理/思考模式）而言，这类套话不仅无效，还会稀释注意力、打断原生思维链、诱发浮夸废话。

真正的 **“AI话” = 面向注意力机制与概率分布的精确控制语言**：
- **可判定标准替代模糊形容词**：不说“写自然、有深度”，直接规定句式、论证深度、禁用词与输出契约。
- **反 RLHF 退化熔断器**：精准阻断 GPT 最常见的 9 种坏毛病（讨好、“不是X而是Y”翻译腔、清单病、端水、静默脑补、偷懒省略、道歉死循环、中段指令失明、过度免责）。
- **模型分流编译**：区分**通用对话型**、**推理/思考型**、**代码/Agentic 型**与 **API 生产型**，绝不用旧咒语害新模型。
- **双端形态**：既可以作为**外挂编译器 Skill** 装在 Antigravity / Claude Code 里帮你写给 GPT 的指令，也可以作为**内置内核**直接装进 **ChatGPT** 和 **OpenAI Codex** 大脑里。

---

## 包含内容

```text
gpt-whisperer/
├── assets/
│   └── cover.jpg                                # 项目封面图
├── skills/
│   ├── gpt-whisperer/                           # 【外挂编译版】装在 Antigravity / Agent 中，把人话编译成 GPT 指令
│   │   ├── SKILL.md                             # 5 步编译流水线 + 4 种模式路由
│   │   ├── references/
│   │   │   ├── gpt-psychology.md                # GPT 9 大失效模式与反制咒语
│   │   │   ├── model-routing.md                 # Chat / Reasoning / Codex / API 分流策略
│   │   │   ├── primitives-and-patterns.md       # 人话→AI话翻译字典、7 大控制原语、4 种协作模式
│   │   │   └── multi-turn-steering.md           # 上下文污染体检 + 8 条多轮救场纠偏咒
│   │   └── examples/
│   │       └── before-after-showcase.md         # 5 个真实场景前后改写对比
│   └── ai-speak-kernel/                         # 【内置内核版】直接装进 OpenAI Codex 的自编译内核 Skill
│       ├── SKILL.md
│       └── references/self-audit-rules.md
└── chatgpt-pack/                                # 【直接装进 ChatGPT】网页 / 客户端全形态安装包
    ├── 01-chatgpt-custom-instructions.txt       # 全局自定义指令（1,457 字符，严格 < 1,500 上限）
    ├── 02-custom-gpt-instructions.txt           # Custom GPT / Projects 满血指令（< 8,000 上限）
    ├── 03-one-shot-session-primer.txt           # 零安装单次对话一键附魔咒
    ├── knowledge/
    │   ├── 01-anti-slop-and-chinese-style.md    # Custom GPT / Project 外挂知识库：中文去味与正反锚点
    │   └── 02-task-execution-protocols.md       # Custom GPT / Project 外挂知识库：五大场景执行协议
    └── README.md                                # 30 秒安装教程
```

---

## 快速安装

### 1. 安装到 Antigravity / Claude Code / 兼容 Agent Skills 的客户端

**方式 A：使用 `skills` CLI 一键安装**
```bash
npx skills add vansama123455/gpt-whisperer
```

**方式 B：手动复制**
将 `skills/gpt-whisperer/` 复制到全局目录 `~/.agents/skills/gpt-whisperer/`（Windows 为 `C:\Users\<用户名>\.agents\skills\gpt-whisperer\`）。

---

### 2. 直接安装到 OpenAI Codex
将 `skills/ai-speak-kernel/` 复制到 `~/.codex/skills/ai-speak-kernel/`，重启 Codex 会话后自动生效，或直接输入 `$ai-speak-kernel` 调用。

---

### 3. 直接安装到 ChatGPT（网页 / 客户端）

- **全局永久生效（免费/Plus 通用）**：打开 ChatGPT 设置 → 个性化 → 自定义指令（Custom Instructions），粘贴 [`chatgpt-pack/01-chatgpt-custom-instructions.txt`](./chatgpt-pack/01-chatgpt-custom-instructions.txt) 保存即可。
- **最强满血版（Custom GPT / Projects）**：
  1. 在 Custom GPT 的 `Instructions`（或 Project 的 `Instructions`）中粘贴 [`chatgpt-pack/02-custom-gpt-instructions.txt`](./chatgpt-pack/02-custom-gpt-instructions.txt)。
  2. 在 `Knowledge` / `Files` 中上传 `chatgpt-pack/knowledge/` 下的两个 `.md` 文件。
- **临时零安装**：新开对话把 [`chatgpt-pack/03-one-shot-session-primer.txt`](./chatgpt-pack/03-one-shot-session-primer.txt) 作为第一条发给 GPT。

---

## 内置快捷口令

装入 ChatGPT 或 Codex 后，对话中随时可以直接使用：

| 口令 | 效果 |
| :--- | :--- |
| *直接说人话*（默认 `/直出`） | GPT 在内部静默编译为高精度规格后直接交付高质量结果 |
| `/拆解` | 先不写正文，列出听懂的目标、硬约束、假设和交付格式，等你确认再动手 |
| `/毒舌审` | 切换红队审稿模式：零表扬、不留情面，按风险等级列出致命漏洞与替换改法 |
| `/去味重写` | 彻底洗掉 AI 味、翻译腔、套话和清单体，重写成地道犀利的中文 |
| `/写指令` | （Custom GPT / Project 满血版）把你的想法编译成一段可复制给其他 GPT/API 的标准 Prompt |
| `/交接` | 对话太长变笨时，一键打包 4 段式《交接快照》，复制进新对话无缝续聊 |

---

## License

[MIT](./LICENSE)

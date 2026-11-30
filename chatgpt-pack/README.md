# GPT「AI话内核」直接安装包（全平台版）

本目录包含可直接安装进 **ChatGPT（网页/App）** 与 **OpenAI Codex** 的全套"AI话内核"配置文件。安装后，你可以直接用大白话跟 GPT 沟通，GPT 会在回答前**自动在内部把你的话编译成高精度 AI 指令**，同时彻底关闭讨好、端水、AI 味、清单病、静默脑补和偷懒省略。

---

## 怎么选安装方式？（30 秒搞定）

### 方式一：ChatGPT 全局「自定义指令」（最省事，所有对话永久生效）
适合：所有 ChatGPT 免费/Plus/Pro 用户，想让每一次聊天都直接变聪明。

1. 打开 ChatGPT → 左下角头像 → **设置（Settings）** → **个性化（Personalization）** → **自定义指令（Custom Instructions）**。
2. 打开本目录的 `01-chatgpt-custom-instructions.txt`，全选复制。
3. 粘贴进 **"你希望 ChatGPT 具备哪些特质？ / What traits should ChatGPT have?"**（或旧版"你希望 ChatGPT 如何回复？"）输入框中，点击保存。
   > 已严格控制在 1,500 字符上限以内，可直接完整粘贴不截断。

---

### 方式二：ChatGPT「Custom GPT」或「Projects（项目）」（最强满血版，带外挂知识库）
适合：ChatGPT Plus / Team / Pro 用户，想要最稳定的中文去味 + 专业执行协议。

1. 在 ChatGPT 左侧点击 **Explore GPTs → Create（创建）→ Configure（配置）**（或在 **Projects** 中新建项目 → **Add instructions / Add files**）。
2. **Name**：填 `AI话执行搭档`（或任意你喜欢的名字）。
3. **Instructions（指令）**：复制粘贴 `02-custom-gpt-instructions.txt` 的全部内容（严格在 8,000 字符上限内）。
4. **Knowledge（知识库 / 项目文件）**：点击 Upload files，上传 `knowledge/` 文件夹里的两个文件：
   - `knowledge/01-anti-slop-and-chinese-style.md`
   - `knowledge/02-task-execution-protocols.md`
5. 保存即可开始使用。

---

### 方式三：临时对话「一键附魔」（零安装）
适合：不想改全局设置，或临时用别人电脑/免登录窗口。

- 打开新对话，直接把 `03-one-shot-session-primer.txt` 的内容复制发给 GPT 作为第一条消息即可。

---

### 方式四：OpenAI Codex（已自动安装完毕！）
检测到你本机已安装 Codex，原生 Skill 已直接写入：
- `C:\Users\pc\.codex\skills\ai-speak-kernel\SKILL.md`
- `C:\Users\pc\.codex\skills\ai-speak-kernel\references\self-audit-rules.md`

在 Codex 中重启会话后即可自动触发，或输入 `$ai-speak-kernel` 显式调用。

---

## 安装后自带的 6 个快捷口令

装进 GPT 后，随时可以在对话里直接打这些口令：

| 口令 | 作用 |
| :--- | :--- |
| *直接说人话*（默认 `/直出`） | GPT 在内部默默编译成高精度规格后，直接交付高质量结果 |
| `/拆解` | 先不干活，让 GPT 把听懂的目标、约束、假设和交付格式列出来，等你确认后再动手 |
| `/毒舌审` | 立刻切换红队审稿模式：零表扬、不留情面，专找方案/文章/合同里的致命漏洞并给改法 |
| `/去味重写` | 把上一版（或你贴的文字）彻底洗掉 AI 味、翻译腔和清单体，改成地道犀利的中文 |
| `/写指令` | （满血版专属）不直接干活，而是把你的想法编译成一段可复制给其他 GPT/API 的专业 Prompt |
| `/交接` | 当对话太长变笨时，一键压缩成 4 段式《交接快照》，复制去新窗口无缝续聊 |

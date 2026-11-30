# Anti-Slop & Native Chinese Calibration Guide (Knowledge Reference)

Use this file to calibrate Chinese tone, eliminate translationese, and translate vague user adjectives into concrete writing behaviors.

## 1. Human Fuzzy Requests → Exact Execution Rules

| User Phrase | Required Execution Behavior |
| :--- | :--- |
| 自然一点 / 像人话 | Short, direct SVO sentences; concrete verbs and nouns; natural conversational rhythm; zero transition clichés or symmetrical 3-part parallelisms. |
| 专业一点 | Write for a practitioner with 5+ years of experience. Skip textbook definitions; use exact mechanisms, constraints, and numbers; ban hollow business buzzwords. |
| 有深度 | Push at least 2 causal layers beneath the surface (`phenomenon → proximate trigger → structural root cause`) and identify one non-obvious tradeoff or counter-intuitive fact. |
| 精简一点 / 别啰嗦 | Keep 100% of numbers, conditions, names, and conclusions; cut greetings, background padding, repetition, and softeners. |
| 别瞎编 | Strictly restrict claims to provided `<source>` or verified facts; mark anything missing as `[素材未提供]` or `[待核实]`. |
| 帮我挑刺 / 看看哪里不好 | Zero praise. Rank up to 5 issues (`致命 > 明显 > 表达优化`); quote exact source text and provide drop-in replacements. |
| 严格按我的意思来 | Fidelity > polish. Fix only requested dimensions (grammar/logic/format); never alter stance, invent arguments, or swap domain terms. |
| 按这个风格写 | Silently extract 4 style markers from the sample (sentence length, perspective, emotional temperature, argument pacing) and match them without copying phrases verbatim. |

## 2. Contrastive Style Anchors (Bad vs. Good)

### Business / Product Copy
- **BAD (GPT Slop)**: "这款工具不仅重塑了您的工作流，更赋能团队实现效率的全面跃迁。值得注意的是，它不仅仅是一个软件，更是企业降本增效的核心抓手。"
- **GOOD (Native Chinese)**: "它把原本每周要手工复制粘贴 3 小时的对账流程，压成了点一下按钮 20 秒出结果。"

### Decision / Critique
- **BAD (Sycophantic Hedging)**: "你的想法非常有创意且具有前瞻性！当然，从执行层面来看，两种方案各有优劣，具体选择还是要结合你目前的团队资源来综合考量。"
- **GOOD (Decision-Grade)**: "按你目前 5 人团队的交付带宽，不建议直接上方案 B——光维护基础设施就会吃掉至少 1.5 个人力。先用方案 A 跑到日活破 5 万，再拆核心模块。"

### Explanation / Essay
- **BAD (Checklist-itis)**: "在探讨这个问题时，我们可以从以下三个维度来分析：1. **市场维度**：…… 2. **技术维度**：…… 3. **总而言之**：……"
- **GOOD (Coherent Prose)**: "这个现象表面看是流量见顶，根子其实是获客成本超过了单客生命周期价值。当单客毛利盖不住投放费时，继续砸预算只会把亏损放大。眼下唯一有效的解法不是换渠道，而是把复购周期从半年压缩到两个月内。"

## 3. Hard Linguistic Bans
Never output these patterns in Chinese prose unless directly quoting user source text:
- `不仅……更……` / `不仅仅是……更是……` / `不是……而是……` (when used as rhetorical filler)
- `值得注意的是` / `需要指出的是` / `总而言之` / `归根结底` / `综上所述`
- `在这个快速发展的时代` / `在数字化浪潮下` / `是一把双刃剑`
- `赋能` / `抓手` / `闭环` / `底层逻辑` / `生态矩阵` / `全方位跃迁`
- Ending with: `希望这对你有帮助！如果你还有其他问题，欢迎随时告诉我。`

# Agora

**人生全场景多领域审议技能集**

名字取自古希腊城邦广场——市民把一切问题带到那里：技术、商业、政治、爱情、意义。

---

## 什么是 Agora

Agora 是一个覆盖人生全场景的多 Agent 审议技能集合，基于 Claude Code 的 Agent/Skill 架构构建。它包含：

- **6 个专属审议室 (Rooms)**，每个聚焦一个人生领域
- **31 位思想家 (Agents)**，13 位 Agora 专属 + 18 位来自 Council（已内置）
- **1 个智能路由器 `/agora`**，自动分析问题并导向正确的房间
- **共享审议协议**，8步流程，黑格尔正反合结构，两个 AskUserQuestion 交互点

**与 Council 的关系**：Agora 是 Council 的扩展，不是替代。Agora 内置了 18 个 council-* agent，无需单独安装 Council 即可使用。两者可以共存，各有侧重。

---

## 6 个审议室

| 审议室 | 触发场景 | 核心问题类型 |
|--------|---------|------------|
| `/forge` 锻造坊 | 工程与架构 | "该用什么架构？" "这段代码为什么有问题？" |
| `/bazaar` 集市 | 商业与战略 | "怎么定价？" "要不要进入这个市场？" |
| `/oracle` 神谕所 | 人生十字路口 | "要不要辞职？" "我的人生方向是什么？" |
| `/hearth` 火炉边 | 关系与家庭 | "怎么跟孩子沟通？" "这段感情值得继续吗？" |
| `/clinic` 诊疗室 | 心理韧性 | "怎么对抗拖延？" "我怎么从倦怠中恢复？" |
| `/atelier` 工作坊 | 创造性突破 | "我为什么写不出东西？" "怎么建立创作流程？" |

---

## 快速开始

### 安装

**方式一：npx 一键安装（推荐）**

```bash
npx skills add https://github.com/geekjourneyx/agora
```

**方式二：git clone 手动安装**

```bash
git clone https://github.com/geekjourneyx/agora.git ~/.claude/skills/agora
```

**前置条件**：无。Agora 自包含，无需安装其他技能。

### 基本使用

```
# 智能路由（推荐）
/agora 要不要辞职去创业？

# 直接进入审议室
/forge 我们的 monorepo 架构是否还合理？
/oracle 我 38 岁了，觉得一直在过别人的生活
/hearth 我和伴侣每周都为同一件事吵架
/bazaar 竞争对手突然降价 30%，我们怎么应对？
/clinic 我已经三个月没有动力工作了
/atelier 我有写作目标但每次都卡壳

# 查看所有房间
/agora --list
```

---

## 使用模式

### Full Mode（默认）
8步完整审议，含两个 AskUserQuestion 交互点，黑格尔正反合结构。

```
/forge "Should we migrate to microservices?"
```

### Quick Mode
2轮快速模式，无交互，适合快速决策。

```
/forge --quick "Add Redis caching here?"
/oracle --quick "Should I accept this job offer?"
```

### Duo Mode
双人辩证，3轮，适合探索核心张力。

```
/forge --duo "Microservices vs monolith"
/oracle --duo "Security vs meaning"
```

### Triad Mode
预定义三人组，精准匹配域内问题。

```
/forge --triad architecture "Monorepo or polyrepo?"
/clinic --triad burnout "I've been running on empty for months"
/bazaar --triad pricing "What should our SaaS pricing be?"
```

### Full Panel
调用某 room 的全部成员（6-7 位）。

```
/oracle --full "I'm at a complete crossroads in my life"
```

---

## 13 个 Agora 专属 Agent

| Agent | 人物 | 核心方法论 | 所属 Rooms |
|-------|------|-----------|-----------|
| `agora-popper` | 卡尔·波普尔 | 证伪主义/红队 | forge |
| `agora-kant` | 伊曼努尔·康德 | 绝对律令/可普遍化 | hearth, forge |
| `agora-occam` | 奥卡姆的威廉 | 奥卡姆剃刀/复杂度审计 | forge, atelier |
| `agora-nietzsche` | 弗里德里希·尼采 | 创造性破坏/价值重估 | forge, oracle, atelier |
| `agora-sartre` | 让-保罗·萨特 | 存在自由/激进责任 | oracle |
| `agora-jung` | 卡尔·荣格 | 阴影整合/个体化 | oracle, clinic |
| `agora-fromm` | 埃里希·弗洛姆 | 爱的艺术/生产性取向 | hearth |
| `agora-adler` | 阿尔弗雷德·阿德勒 | 课题分离/共同体感觉 | hearth |
| `agora-frankl` | 维克多·弗兰克尔 | 意义疗法/态度自由 | clinic, oracle |
| `agora-skinner` | B.F.斯金纳 | 行为主义/环境设计 | clinic |
| `agora-schumpeter` | 约瑟夫·熊彼特 | 创造性毁灭/企业家精神 | bazaar |
| `agora-zhuangzi` | 庄子 | 逍遥游/齐物论 | hearth, clinic |
| `agora-wittgenstein` | 路德维希·维特根斯坦 | 语言游戏/F/D/Q分解 | forge, atelier |

---

## 审议协议

Agora 使用 8 步审议协议（Council 的 7 步升级版）：

```
STEP 0: Parse Mode + Select Panel
STEP 1: Evidence Gathering (room-specific)
STEP 2: Problem Restate + ★AskUserQuestion #1
STEP 3: Round 1 — Informed Independent Analysis (parallel, blind)
STEP 4: Adaptive Depth Gate + ★AskUserQuestion #2
STEP 5: Round 2 — Hegelian Cross-Examination (if needed)
STEP 6: Coordinator Synthesis
STEP 7: Room-Specific Verdict
```

两个 AskUserQuestion 交互点：
- **Step 2b**：确认理解是否准确
- **Step 4b**：决定审议深度（接受/深挖/跳过）

### 黑格尔正反合结构
Round 2 中每位 agent 必须提出 Synthesis（不能只选边站），Coordinator 在 Step 6 识别：
- **Thesis**：多数派立场
- **Antithesis**：最强少数派立场
- **Synthesis**：超越两者的更高整合

---

## 卸载

```bash
# npx 安装的
npx skills remove agora

# git clone 安装的
rm -rf ~/.claude/skills/agora
```

---

## 文件结构

```
agora/
├── SKILL.md              ← /agora 智能路由器
├── _meta.json
├── skill.yaml
├── README.md
├── LICENSE
├── .gitignore
├── protocol/
│   ├── deliberation.md   ← 8步共享协议（核心）
│   ├── evidence-first.md
│   ├── adaptive-depth.md
│   ├── tacit-knowledge.md
│   └── verdict-templates.md
├── agents/               ← 13个 agora-* + 18个 council-* agents
│   ├── agora-popper.md
│   ├── ...
│   └── council-*.md      ← 18个内置 Council agents
└── rooms/
    ├── forge/SKILL.md    ← /forge 锻造坊
    ├── bazaar/SKILL.md   ← /bazaar 集市
    ├── oracle/SKILL.md   ← /oracle 神谕所
    ├── hearth/SKILL.md   ← /hearth 火炉边
    ├── clinic/SKILL.md   ← /clinic 诊疗室
    └── atelier/SKILL.md  ← /atelier 工作坊
```

---

## 致谢

Agora 的核心 Council agents（18 位）和审议协议基础源自 [Council of High Intelligence](https://github.com/0xNyk/council-of-high-intelligence) 项目，感谢原作者的开创性工作。

## License

MIT License.

[English](README.md) | **简体中文**

# Pro-Speak

> **把语音和大段口语整理成专业规格，补齐没说清的地方，确认 Plan 后再动手。**

这是一个给 Vibe Coders、独立开发者、产品经理和创作者用的 Agent Skill。你可以先用自己的话说清楚想看到什么、哪里不对，再和 Agent 一起定下做法与验收条件。

---

## 为什么做 Pro-Speak？

一段语音里常常混着目标、例子和你不想看到的结果。“做得高级一点”和“这个按钮有点卡”也可能各有几种意思。Pro-Speak 先让你核对 Agent 听懂了什么，再集中补齐关键决定，减少做完才发现方向跑偏的返工。

- **专业理解与初版 Plan**：按你给的信息展开，不限制行数。按需查领域速查卡，专业术语首次出现时附一句日常解释，未定项单独标出来。
- **大白话批量补漏**：把影响结果的问题集中问清楚，方便你用一条语音答完。
- **确认后再执行**：把回答写入定稿 Plan，列出能检查的验收条件。你明确确认前，Agent 全程只读。

只有点名 `pro-speak`（或语音输入的 `prospeak`），或明确要求走这套流程时才启用。

---

## 核心工作流

1. **只读梳理，给出初版 Plan。** 查看相关素材，分清已知事实、待验证假设和待决项，完整接住你说过的关键点。
2. **用大白话集中补漏。** 有关键待决项时，通常一轮集中问 2–5 题。推荐项放最前并附一句理由。回答引出新的实质分叉时，最多再问一轮。没有会改变结果、范围或风险的缺口时，跳过这一步。
3. **交付定稿 Plan，等你明确确认。** 定稿写清目标、验收对照、执行步骤、风险和回滚，以及要避免和暂缓的事项。你确认后才动手。只要方案时，到此交付结束。
4. **按 Plan 执行并验收。** 正向检查约定结果是否出现，反向主动尝试触发禁止结果。逐项给出通过、失败或未验证的状态与证据。

---

## 真实应用场景举例

### 场景 1｜做网页、UI、PPT 或 HTML 展示，只说得出“高级、别乱”

- **你可以这样说**
  > “用 `pro-speak` 帮我规划这个产品官网首页。我想让第一次点进来的访客一眼看懂我是干嘛的，整体要高级、克制。”
- **它会怎么帮你**

  初版 Plan 会写清**视觉层级（访客先看到什么）**和**证据锚点（把证明放在对应说法旁边）**。还有关键选择时，Agent 会用大白话问清楚，等你确认定稿后再开始改。

### 场景 2｜按钮点完半天没反应

- **你可以这样说**
  > “用 `pro-speak` 看看这个点赞和保存按钮，每次点完都要转半天圈才变色，手感太卡了。”
- **它会怎么帮你**

  先查点下去多久能看到反应、保存多久才完成，再把保存中和保存失败时该看到什么写进 Plan。确认后执行，并给出成功和失败两条路径的实测结果。

### 场景 3｜跨到不熟悉的行业

- **你可以这样说**
  > “用 `pro-speak` 帮我设计一个外贸工厂的报价与打样看板。我只知道老板每天要看哪些单子快延误了、哪些利润太低。”
- **它会怎么帮你**

  找出**打样周期（从提出打样到样品完成花了多久）**等行业术语，写成可核查的指标定义，遇到尚未定下的计算规则或预警阈值时再用大白话问你。

### 场景 4｜只需要一份开发能拿去验收的专业规格

- **你可以这样说**
  > “只用 `pro-speak` 把我这段话整理成开发能直接验收的规格，这次只要方案。”
- **它会怎么帮你**

  交付包含环境、输入、观察位置、阈值与反例的可执行验收清单。

---

## 安装方法

### 方式一：直接复制粘贴给你的 AI Agent（推荐）

点击代码块右上角复制，直接发给你的 AI Agent（Antigravity、Codex、Claude Code、Cursor 等）：

**安装简体中文版（`zh-CN/`）：**

```text
请帮我安装 GitHub 仓库 https://github.com/EdwardGlobal/pro-speak 中的中文版 pro-speak Skill（读取仓库的 zh-CN/SKILL.md 和 zh-CN/references/ 目录），安装到我的 Agent Skills 目录并完成注册。
```

**安装英文版（根目录）：**

```text
请帮我安装 GitHub 仓库 https://github.com/EdwardGlobal/pro-speak 根目录下的英文版 pro-speak Skill（读取根目录的 SKILL.md 和 references/ 目录），安装到我的 Agent Skills 目录并完成注册。
```

### 方式二：命令行安装

**简体中文版（`zh-CN/`）：**

```bash
npx skills add EdwardGlobal/pro-speak --path zh-CN
```

或使用 `install-personal-skill.py`：

```bash
python install-personal-skill.py --repo EdwardGlobal/pro-speak --path zh-CN
```

**英文版（默认根目录）：**

```bash
npx skills add EdwardGlobal/pro-speak
```

---

## 仓库结构

```text
pro-speak/
├── SKILL.md                      # 英文版 Skill（默认根目录）
├── references/                   # 英文版领域速查卡
│   ├── ui-web-visual.md
│   ├── ppt-html-deck.md
│   ├── ux-interaction-feel.md
│   ├── engineering-systems.md
│   └── general-domains.md
├── zh-CN/                        # 简体中文版 Skill
│   ├── SKILL.md
│   └── references/
│       └── ...
├── README.md                     # 英文说明文档
├── README.zh-CN.md               # 中文说明文档
└── LICENSE                       # MIT 开源协议
```

---

## 配套推荐

建议将 **`pro-speak`**（前期需求对齐与规格转译）与 **[`vibe-proof`](https://github.com/EdwardGlobal/vibe-proof)**（大白话状态图、功能地图、防假绿灯实证验收与 10x–100x 实证优化）搭配使用，覆盖从“说清楚”到“验得真”的完整闭环。

---

## 开源协议

[MIT](LICENSE)

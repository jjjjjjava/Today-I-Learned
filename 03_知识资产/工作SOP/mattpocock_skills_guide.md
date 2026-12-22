# Matt Pocock Skills 实战使用手册（Antigravity 专属版）

这套技能的核心设计理念是：**拒绝凭感觉盲写代码（Vibe Coding），用工程化反馈环与领域建模掌控每一步**。

> [!NOTE]
> 本插件已安装在 Antigravity 专属目录 [plugin.json](file:///Users/panruiqi/.gemini/config/plugins/mattpocock-skills/plugin.json) 下，仅对 Antigravity 生效，不会干扰电脑上的其他工具。你可以随时在 [mattpocock-skills](customization://mattpocock-skills) 面板中查看或管理全部 27 个技能。

---

## 一、 三种触发方式

1. **直接点名调用（最推荐，适合流程编排）**
   直接在对话框中说出技能名，例如：
   * `运行 setup-matt-pocock-skills 初始化当前项目`
   * `用 grill-with-docs 帮我梳理一下这个新功能`
   * `按 diagnosing-bugs 流程排查这个报错`
2. **自然语言自动触发（适合底层工程纪律）**
   当你提出“用 TDD 写”、“帮我做代码审查”、“写一下 PR 描述”、“给这段复杂的配置写个引导脚本”时，Antigravity 会自动激活 `tdd`、`code-review`、`pr`、`wizard` 等技能。
3. **迷路时召唤导航员**
   拿不准当前该用哪个技能时，直接发送：
   * `运行 ask-matt，看看我现在的场景适合走哪个流程`

---

## 二、 核心工作流全景图

```mermaid
flowchart TD
    Start["开始工作"] --> Init["首次进入仓库: setup-matt-pocock-skills"]
    Init --> Scale{"项目或需求规模?"}

    Scale -->|"超大型 / 方向模糊"| Wayfinder["wayfinder: 绘制决策地图并逐个拍板"]
    Scale -->|"常规新功能 / 改造"| Grill["grill-with-docs: 连环追问对齐需求 + 更新 GLOSSARY 与 ADR"]
    Scale -->|"无代码仓库纯聊方案"| GrillMe["grill-me: 纯对话需求拷问"]

    Wayfinder --> ToSpec["to-spec: 合成标准技术规格 Spec"]

    Grill --> Unsure{"有拿不准的设计或外部依赖?"}
    Unsure -->|"需查文档或源码"| Research["research: 后台子代理调研并输出引用文档"]
    Unsure -->|"需看 UI 或验证状态逻辑"| Proto["handoff -> prototype -> handoff: 独立分支写抛弃型原型"]
    Unsure -->|"需向他人确认业务"| Quest["to-questionnaire: 生成针对性问卷"]
    Research --> Grill
    Proto --> Grill
    Quest --> Grill

    Grill --> Size{"是否需要拆分为多步开发?"}
    Size -->|"小改动: 单次会话可完成"| ImpSingle["implement: 直接驱动 TDD 编码 + 双轴 Code Review"]
    Size -->|"中大型需求"| ToSpec

    ToSpec --> ToTickets["to-tickets: 拆解为带阻塞依赖关系的曳光弹任务单"]
    ToTickets --> ExecMode{"选择执行模式"}
    ExecMode -->|"逐单精细推进"| ImpTicket["每个 Ticket 新开干净会话运行 implement"]
    ExecMode -->|"全自动并发推进"| ImpSpec["implement-spec: 按依赖图并行派发子代理合入集成分支"]

    ImpSingle --> PR["pr: 生成带前后对比证据与风险评估的 PR 描述"]
    ImpTicket --> PR
    ImpSpec --> PR
    PR --> Retro["retro: 复盘会话并加固开发环境与 AGENTS.md 规范"]
```

---

## 三、 四大高频场景实战手册（附可直接复制的话术）

### 场景 1：新项目开荒（从 0 到 1）

#### 第 1 步：初始化仓库配置（每个仓库仅需跑一次）
打开新项目工作区后，先建立任务追踪与文档规范：

```text
运行 setup-matt-pocock-skills，帮我初始化当前仓库的工程技能配置。
```

* **它会做什么**：询问你使用哪种 Issue 追踪器（GitHub Issues、GitLab Issues，或**纯本地文件目录 `.scratch/`**）、分诊标签（Triage Labels），以及领域文档（`GLOSSARY.md` 和 ADR 架构决策目录）的存放位置，并写入项目的 `AGENTS.md` / `CLAUDE.md`。

#### 第 2 步：立项破局
* **如果是目标明确的中小项目** 👉 直接跳到【场景 2】的 `grill-with-docs`。
* **如果是规模庞大、架构还不清晰的开荒项目（一次对话装不下）** 👉 使用 `wayfinder`：

```text
我们要从零做一个 [项目简介]，目前技术路径还有很多不确定项。请运行 wayfinder，帮我建立决策地图（Decision Tickets），我们逐个拍板。
```

---

### 场景 2：开发新需求（日常黄金流水线 `Idea → Ship`）

> [!IMPORTANT]
> **上下文卫生原则（Context Hygiene）**：从 `grill-with-docs` 到 `to-spec` 再到 `to-tickets`，请保持在**同一个连续的对话窗口**内完成（不要中途清空），这样拆出来的任务单才能完整继承前面拷问出的所有细节。等任务单落盘后，再开启新对话去执行每个 `implement`。

#### 第 1 步：灵魂拷问对齐需求 + 沉淀领域术语（`grill-with-docs`）
不要一上来就让 AI 写代码，先对齐设计树：

```text
我想做一个新需求：[简要描述你的需求]。
请运行 grill-with-docs，向我提问以理清所有设计分支和边界条件，并同步更新项目的 GLOSSARY.md 和 ADR。
```

* **支线工具（按需穿插）**：
  * **调研外部库/API**：`用 research 在后台调研一下 [某技术/API] 的最佳实践并落盘成文档`
  * **写原型验证交互/状态**：`用 prototype 帮我写一个单文件 HTML 原型，验证一下 [某状态流转/几个 UI 变体]`
  * **听不懂 AI 刚才说的话**：`运行 wait-what，结合项目的 GLOSSARY 用大白话重新解释一下你刚才那段话`

#### 第 2 步：定稿 Spec 并拆解任务单（`to-spec` → `to-tickets`）
当 `grill-with-docs` 拷问结束、所有分支都达成一致后：

* **如果是半小时内能搞定的小需求**：
  ```text
  需求已经清晰了，直接运行 implement 开始实现吧。
  ```
* **如果是中大型需求**：
  ```text
  现在我们已经对齐所有细节了，请先运行 to-spec 生成正式的技术规格说明。
  ```
  *(等 Spec 生成确认后，继续在同一窗口发送)*：
  ```text
  接着运行 to-tickets，把这份 Spec 拆解为带阻塞依赖关系的曳光弹（Tracer-Bullet）任务单。
  ```

#### 第 3 步：编码落地（`implement` 或 `implement-spec`）
任务单生成完毕后，你有两种推进方式：

* **方式 A：逐单推进（掌控感最强）**
  新开一个干净的对话窗口，针对第一个无阻塞的 Ticket 发送：
  ```text
  请运行 implement，实现任务单 [Ticket 编号或文件路径]。
  ```
* **方式 B：全自动并发推进（适合整块交付）**
  ```text
  请运行 implement-spec，按任务依赖图并行调度子代理，在集成分支上完成整份 Spec 的开发。
  ```

---

### 场景 3：预见与预防 Bug（把隐患拦在上线前）

这套技能通过 4 道防线把绝大多数 Bug 消灭在萌芽期：

| 防线阶段 | 技能名称 | 核心作用 | 可直接复制的唤醒话术 |
| :--- | :--- | :--- | :--- |
| **1. 模块设计期** | `codebase-design` | 用“深模块（Deep Modules）”理念设计接口：接口极简、内部隐藏复杂性、在清晰的接缝（Seam）处测试 | `结合 codebase-design 的深模块原则，帮我设计 [某模块] 的接口与测试接缝` |
| **2. 编码实现期** | `tdd` | 严格执行“红 → 绿 → 重构”垂直切片循环，先写会失败的测试再写实现，杜绝 AI 盲写漏边界 | `请严格使用 tdd 技能（红-绿-重构），每次一个垂直切片来开发 [某具体行为]` |
| **3. 提交审查期** | `code-review` | 启动两个互不污染的并行子代理，同时做 **Standards（代码规范+坏味道）** 与 **Spec（需求还原度）** 双轴对比审查 | `运行 code-review，审查当前分支相对于 main 的所有改动` |
| **4. 日常保养期** | `improve-codebase-architecture` | 定期扫描代码库里的浅模块与高耦合痛点，生成可视化 HTML 架构报告并引导重构 | `运行 improve-codebase-architecture，扫描当前代码库并生成深模块重构候选报告` |

---

### 场景 4：遇见疑难 Bug（科学排障与防再犯闭环）

遇到报错、偶发崩溃或性能回退时，最忌讳让 AI 凭猜测反复改代码。请按以下三步闭环：

#### 第 1 步：受控排障循环（`diagnosing-bugs`）
```text
我现在遇到了一个棘手的 Bug：[粘贴报错信息 / 复现现象]。
请严格运行 diagnosing-bugs 流程，在建立能稳定复现标红的反馈环之前不要乱猜或修改业务代码。
```
* **它的强制 6 步纪律**：
  1. 建立一条能稳定复现该 Bug 的单行命令（见到 Red）；
  2. 最小化复现输入；
  3. 提出可证伪假设；
  4. 打点/加探针验证假设；
  5. 实施最小修复（见到 Green）；
  6. 将复现用例固化为回归测试。

#### 第 2 步：复盘加固环境，让同类 Bug 绝不再犯（`retro`）
Bug 修好后，**不要立刻关掉对话窗口**，趁热打铁运行：
```text
Bug 已经修好了。请基于刚才的排障过程运行 retro，看看我们可以给代码库加什么自动化检查、规范或工具来彻底防止同类问题再次发生。
```
* **它会做什么**：它不改业务功能，而是帮你把“人为教训”转化为“确定性防线”（例如补充一条 Linter 规则、修改 `AGENTS.md` 中的编码禁令、优化目录导航说明）。

#### 附：当外部 Bug 单和零散诉求堆积如山时（`triage`）
```text
运行 triage，帮我分诊并核实当前未处理的 Issue，把它们转化为可直接交给 implement 执行的标准任务单。
```

---

## 四、 27 个技能完整速查表

### A. 工程研发类（Engineering - 20 个）

| 技能名称 | 类型 | 一句话功能说明 | 典型使用时机 |
| :--- | :--- | :--- | :--- |
| `ask-matt` | 流程导航 | 全局技能路由器，帮你判断当前该走哪条工作流 | 忘了技能名或不确定下一步怎么走时 |
| `setup-matt-pocock-skills` | 初始化 | 配置仓库的 Issue 追踪器、标签体系与领域文档路径 | 新接手或新建代码仓库的第一次会话 |
| `wayfinder` | 宏观规划 | 通过“决策任务单地图”消解超大型项目的未知迷雾 | 跨多会话的大型新项目或方向模糊的巨型特性 |
| `grill-with-docs` | 需求对齐 | 连环提问拷问需求细节，并同步维护 `GLOSSARY.md` 与 ADR | 在代码仓库中启动任何新功能或重构前 |
| `domain-modeling` | 领域建模 | 锤炼项目统一术语表（Ubiquitous Language）与架构决策记录 | 发现代码中概念命名混乱、一词多义或需记 ADR 时 |
| `to-spec` | 规格定稿 | 将讨论成熟的对话合成为结构化 Spec 并发布到追踪器 | `grill-with-docs` 或 `wayfinder` 达成共识后 |
| `to-tickets` | 任务拆解 | 将 Spec 拆解为声明了阻塞依赖边的曳光弹（Tracer-Bullet）任务单 | Spec 定稿后、正式写代码前 |
| `implement` | 单票开发 | 按单个 Ticket 或小Spec 驱动 TDD 开发并以双轴 Code Review 收尾 | 执行单个 Ticket 或半小时内的小需求 |
| `implement-spec` | 并发开发 | 将整套 Tickets 作为任务图，并行调度子代理在集成分支上完成开发 | 希望全自动跑完整个 Spec 的所有任务单时 |
| `tdd` | 编码纪律 | 红-绿-重构（Red-Green-Refactor）垂直切片测试驱动开发 | 编写核心业务逻辑、修复缺陷或需要高质量单测时 |
| `codebase-design` | 架构词汇 | 深模块（Deep Modules）设计原则：极简接口、深层实现、清晰接缝 | 设计新模块接口、纠结测试边界怎么划分时 |
| `improve-codebase-architecture` | 架构体检 | 扫描代码库寻找模块深化机会，输出可视化 HTML 报告并引导拷问 | 每隔几天做代码库健康保养、感觉代码变乱时 |
| `diagnosing-bugs` | 科学排障 | 6 步受控排障环（建复现环 → 最小化 → 假设 → 探针 → 修复 → 回归测试） | 遇到疑难 Bug、偶发闪烁测试或性能回退时 |
| `code-review` | 双轴审查 | 并行启动两个子代理分别按“代码规范（Standards）”与“需求规格（Spec）”审查 Diff | 代码写完准备合入前、或审查某个分支/PR 时 |
| `pr` | 提交交付 | 生成包含最小可视化摘要、前后验证证据及回滚风险评估的 PR 描述 | 准备发起 Pull Request / Merge Request 时 |
| `prototype` | 原型探路 | 编写抛弃型（Throwaway）可运行代码或单文件多变体 HTML 来回答设计问题 | 光靠脑补拿不准状态模型或 UI 长相时 |
| `research` | 后台调研 | 派后台子代理查阅高可信一手资料/文档，在仓库生成带引用的调研报告 | 需要查第三方 SDK 文档、API 限制或技术选型事实时 |
| `triage` | 问题分诊 | 按状态机处理外部提过来的原始 Bug 单与需求，核实并转化为 AI 可执行任务单 | 面对一堆别人提的或杂乱的未处理 Issue 时 |
| `wizard` | 人工向导 | 为必须人类亲手操作的步骤（配云厂商密钥、后台点选、迁移切换）生成交互式 Bash 向导脚本 | 遇到 AI 无法代劳的第三方控制台配置或环境变量录入时 |
| `retro` | 工程复盘 | 会话结束后复盘过程痛点，升级 Linter、脚本和 `AGENTS.md` 等工程底座 | 每次开发完结或刚踩完大坑准备清空对话前 |

---

### B. 通用效率与沟通类（Productivity - 7 个）

| 技能名称 | 类型 | 一句话功能说明 | 典型使用时机 |
| :--- | :--- | :--- | :--- |
| `grill-me` | 方案拷问 | 无状态版的连环追问访谈（不写本地 `GLOSSARY.md` 和 ADR） | 不在代码仓库里（如写文章、定个人计划、聊纯方案）时 |
| `grilling` | 访谈原语 | 底层访谈引擎（事实由 AI 自己查，决策由人类拍板） | 被 `grill-me` / `grill-with-docs` / `wayfinder` 自动调用 |
| `handoff` | 跨会话交接 | 将当前会话上下文浓缩为便携的 Markdown 交接文档 | 需要切到另一个目录（如写原型）、换工具或交给同事继续时 |
| `wait-what` | 降维重讲 | 当 AI 的回复太晦涩或没讲到点子上时，结合术语表用大白话补齐背景重讲一遍 | 对话中途任何时候觉得“等下，你刚说的啥意思？”时 |
| `to-questionnaire` | 向外提问 | 当卡点在别人的脑子里（产品经理、客户、后端同事）时，生成一份发给对方填的精准问卷 | 需要找外部人员确认业务规则或接口约定时 |
| `teach` | 渐进教学 | 把当前目录作为有状态的教学工作区，跨多次会话手把手教你掌握一门新技术或概念 | 想系统学习某个技术栈、源码或新概念时 |
| `writing-for-agents` | 提示词工程 | 编写供 AI Agent 阅读的文档规范（`SKILL.md`、`AGENTS.md`、渐进式披露指针） | 当你想自己写新 Skill 或优化项目的 `AGENTS.md` 时 |

---

## 五、 插件维护备忘

* **安装路径**：`/Users/panruiqi/.gemini/config/plugins/mattpocock-skills/`（包含 [plugin.json](file:///Users/panruiqi/.gemini/config/plugins/mattpocock-skills/plugin.json) 与 `skills/` 下的 27 个子目录）。
* **本地备份文档**：本手册已同步保存至插件目录内的 [USAGE-CN.md](file:///Users/panruiqi/.gemini/config/plugins/mattpocock-skills/USAGE-CN.md)，以后在任何新对话中都可以直接打开查阅。
* **启用 / 停用**：点击 [mattpocock-skills](customization://mattpocock-skills) 即可在图形界面一键开关。
* **版本升级**：后续如果需要同步上游 GitHub 仓库（`https://github.com/mattpocock/skills`）的更新，只需在对话中对我说：*“帮我从 GitHub 拉取最新的 `mattpocock/skills` 更新到我的 `mattpocock-skills` 插件目录，并开放全部技能的模型发现”* 即可。

# AI 工作 Skill 清单与安装 SOP

- 维护人：潘锐琦
- 创建日期：2026-12-22
- 关联文档：[Android 入职 SOP](Android入职SOP.md)
- 收录范围：日常研发、性能排障、工程协作、技术学习及高频自建个人沟通类 Skill（及强相关提效插件）；其余纯娱乐/临时试用的 Skill 不收录于此文档。

---

## 一、存放与分发格局（避免重复安装）

本机跨工具共用 4 套 Skill 路径，换机或新增 Skill 时先看归属，**同一套 Skill 在同一个工具里只保留一种安装渠道**，避免重复加载占上下文：

| 路径 | 定位 | 典型内容 | 注意事项 |
| --- | --- | --- | --- |
| `~/.agents/skills/` | 跨 Agent 公共目录 | `perfetto`、`flutter-jank` | Antigravity / Codex 等会自动扫描；配套可执行脚本在 `~/.agents/bin/` |
| `~/.skills-manager/skills/` | `skills-manager` 中心仓 | `brainstorming`、`session-handoff`、`internal-comms`、`sq3r-reading`、`mobile-git-flow` | 统一安装后通过软链分发到 `~/.gemini/config/skills/`、`~/.claude/skills/`、`~/.codex/skills/` |
| `~/.gemini/config/skills/` | Antigravity 直放目录 | `chat-psychology`、`deep-research`、`gemini-frontend-design` | 除 `skills-manager` 分发软链外，也放本地直建 Skill 与 Gemini 原装 Skill；若改放 `~/.agents/skills/` 则勿在此重复保留 |
| `~/.gemini/config/plugins/` / `~/.claude/plugins/` | 客户端插件目录 | `mattpocock-skills`、`agy-fast`、`agy-powertools`、`claude-mem` | 插件自带规则、MCP 或更新机制，装了插件就不要再用 `npx skills` 重复拷单文件 |

> **已知重复提醒**：当前旧机在 `~/.agents/skills/` 里残留了 `domain-modeling`、`grill-with-docs`、`grilling`，在 `~/.skills-manager/skills/` 里残留了 `improve-codebase-architecture`，它们都已包含在 `mattpocock-skills` 插件中。新机还原时统一走插件渠道即可，无需重复安装。

---

## 二、核心工作 Skill 清单

### 1. 性能分析与排障

| Skill | 作用与触发时机 | 来源类型 | 上游 / 本地备份 | 安装渠道 |
| --- | --- | --- | --- | --- |
| `perfetto` | Android / Linux / Chrome trace 录制与 PerfettoSQL 查询分析（含内存、GPU、调度，自带 `trace_processor`） | 公开上游（Google 官方） | [官方文档](https://perfetto.dev/docs/getting-started/using-ai) · [源码目录](https://github.com/google/perfetto/tree/main/ai/skills/perfetto) | 官方 `agents-install` 脚本 → `~/.agents/` |
| `flutter-jank` | Flutter 掉帧分诊（4 条核心 PerfettoSQL，先拆 UI 与 Raster 线程及 `PipelineFull` 反压，再定位原因） | 本地自建（无远程上游） | [flutter-jank-SKILL.md](flutter-jank-SKILL.md) | 从同目录备份拷回 `~/.agents/skills/flutter-jank/SKILL.md` |

### 2. 工程研发主流程套件（`mattpocock-skills`）

- **来源**：https://github.com/mattpocock/skills （27 个可组合工程 skill，当前版本 `v1.3.2`）
- **实战手册**：[Matt Pocock Skills 实战使用手册（Antigravity 专属版）](mattpocock_skills_guide.md)（含工作流全景图、4 大高频场景话术与全部 27 个技能速查表）
- **高频主链路**：
  - 方案澄清与拆解：`grill-me` / `grill-with-docs` → `to-spec` → `to-tickets` → 新会话 `implement` / `implement-spec`
  - 排障与质量闭环：`diagnosing-bugs`（先建红绿反馈环再假设）、`tdd`、`code-review`、`prototype`
  - 架构与文档资产：`domain-modeling`、`codebase-design`、`improve-codebase-architecture`、`writing-for-agents`、`setup-matt-pocock-skills`
  - 日常辅助：`ask-matt`、`handoff`、`pr`、`research`、`retro`、`triage`、`wayfinder`、`wizard`、`to-questionnaire`、`teach`、`wait-what`

### 3. 方案发散、交接、沟通与技术精读（`skills-manager` 托管）

| Skill | 作用与触发时机 | 来源类型 | 上游地址 |
| --- | --- | --- | --- |
| `brainstorming` | 动手做新功能、改行为、做设计前的方案发散与需求收敛 | 公开上游 | https://github.com/obra/superpowers/tree/main/skills/brainstorming |
| `session-handoff` | 长会话上下文将满、阶段性收尾或切换会话时生成交接文档 | 公开上游 | https://github.com/softaworks/agent-toolkit/tree/main/dist/plugins/session-handoff/skills/session-handoff |
| `internal-comms` | 撰写内部沟通文档（周报、3P 进展、领导同步、事故复盘、FAQ） | 公开上游 | https://github.com/anthropics/skills/tree/main/skills/internal-comms |
| `sq3r-reading` | 技术书籍或长文档按 SQ3R（浏览、提问、精读、复述、复习）做主动笔记 | 公开上游 | https://github.com/phillips-jon/note-taking-skills/tree/main/plugins/note-taking-methods/skills/sq3r-reading |

### 4. 移动端个人 Git 工作流（本地私有）

| Skill | 作用与触发时机 | 来源类型 | 本地备份 |
| --- | --- | --- | --- |
| `mobile-git-flow` | 仅显式点名调用，协助单人移动端开分支、`fix` 判定、提交、提测与发布 MR（先出方案再等确认） | 本地私有（无公开上游） | [mobile-git-flow-SKILL.md](mobile-git-flow-SKILL.md) |

### 5. 一对一聊天心理与沟通分析（本地自建融合）

| Skill | 作用与触发时机 | 来源类型 | 上游 / 本地备份 | 安装渠道 |
| --- | --- | --- | --- | --- |
| `chat-psychology` | 实时拆解 1v1 聊天消息（表层字面 → 情绪层 → 需求与 Gottman 连结信号），结合依恋理论、NVC 与 Chris Voss 战术共情（Mirroring / Labeling / 校准提问）打破“一问一答”被动循环，支持发前预演与换位模拟；禁用泡学套话与瞎猜好感度 | 本地自建融合（基于 2 个 MIT 开源上游精简整合） | [chat-psychology/SKILL.md](chat-psychology/SKILL.md)（含 `references/`）· 上游：[partner-text-coach](https://github.com/curiositech/some_claude_skills/tree/main/.claude/skills/partner-text-coach) · [wondelai/negotiation](https://github.com/wondelai/skills/tree/main/negotiation) | 从同目录 `chat-psychology/` 整目录拷回 `~/.gemini/config/skills/chat-psychology` |

### 6. Google Gemini 原装参考（留存说明）

`deep-research`（多子 agent 并发深度调研）与 `gemini-frontend-design`（Web / 前端界面设计）为 Google Gemini 原装 skill（`origin: gemini-original`），存放在 `~/.gemini/config/skills/`，按需随环境保留即可。

---

## 三、新机还原安装 SOP

按下面顺序执行，约 5–10 分钟可完整恢复工作 Skill 环境。

### 1. 安装 Perfetto 官方 Skill

- [ ] 运行官方安装脚本到 `~/.agents`（会自动生成 `~/.agents/skills/perfetto` 与 `~/.agents/bin/trace_processor`）：

```bash
curl -fsSL https://get.perfetto.dev/agents-install | python3 - --target ~/.agents
```

- [ ] 将 `trace_processor` 加入 shell `PATH`（写入 `~/.zshrc`）并验证首次下载二进制正常：

```bash
export PATH="$HOME/.agents/bin:$PATH"
trace_processor --version
```

> 如需在 Claude Code / Codex 里单独走插件市场，官方也支持：
> - Claude Code：`/plugin marketplace add google/perfetto@ai-agents` 后 `/plugin install perfetto@perfetto`
> - Codex：`codex plugin marketplace add google/perfetto --ref ai-agents`
> 选一种即可，避免与 `~/.agents/skills/perfetto` 重复。

### 2. 安装 `mattpocock-skills` 套件

- [ ] 按使用的客户端选择对应插件方式安装（插件自动更新，不要再叠加 `npx skills`）：

```bash
# Claude Code
claude plugin install mattpocock-skills@claude-plugins-official

# Codex
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock

# 其他不支持插件的客户端（或需要本地可编辑副本时）
npx skills@latest add mattpocock/skills
```

- [ ] Antigravity 环境在插件管理器（或 `~/.gemini/config/plugins/mattpocock-skills`）安装并启用 `mattpocock-skills`。
- [ ] 进入新项目仓库后，首次运行一次 `/setup-matt-pocock-skills` 初始化该仓库的 issue/docs 约定。

### 3. 通过 `skills-manager` 导入日常工作与学习 Skill

- [ ] 安装/启动 `skills-manager`，依次从以下 Git 源添加并开启同步到 Antigravity / Claude Code / Codex：
  - `brainstorming`：`https://github.com/obra/superpowers/tree/main/skills/brainstorming`
  - `session-handoff`：`https://github.com/softaworks/agent-toolkit/tree/main/dist/plugins/session-handoff/skills/session-handoff`
  - `internal-comms`：`https://github.com/anthropics/skills/tree/main/skills/internal-comms`
  - `sq3r-reading`：`https://github.com/phillips-jon/note-taking-skills/tree/main/plugins/note-taking-methods/skills/sq3r-reading`

### 4. 还原本地私有 / 自建 Skill

本地私有与自建融合 Skill 备份直接存放在本 SOP 同一目录，通过相对链接维护：

- [ ] **还原 `flutter-jank`**（源文件：[flutter-jank-SKILL.md](flutter-jank-SKILL.md)）：

```bash
mkdir -p ~/.agents/skills/flutter-jank
cp "/Users/panruiqi/develop/daily/Today-I-Learned/03_知识资产/工作SOP/flutter-jank-SKILL.md" \
   ~/.agents/skills/flutter-jank/SKILL.md
```

> **注意**：如果新机的 macOS 用户名不是 `panruiqi`，还原后检查 `~/.agents/skills/flutter-jank/SKILL.md` 第 35 行的 `export PATH="/Users/panruiqi/.agents/bin:$PATH"`，改成新机实际路径（或 `$HOME/.agents/bin`）。

- [ ] **还原 `mobile-git-flow`**（源文件：[mobile-git-flow-SKILL.md](mobile-git-flow-SKILL.md)）：

```bash
mkdir -p ~/.skills-manager/skills/mobile-git-flow/agents
cp "/Users/panruiqi/develop/daily/Today-I-Learned/03_知识资产/工作SOP/mobile-git-flow-SKILL.md" \
   ~/.skills-manager/skills/mobile-git-flow/SKILL.md
cat <<'EOF' > ~/.skills-manager/skills/mobile-git-flow/agents/openai.yaml
interface:
  display_name: "移动端 Git 工作流"
  short_description: "手动调用后，按意图协助单人开发、修复、提测与发布 MR，先确认再操作"
  default_prompt: "使用 $mobile-git-flow 帮我判断这个修复该在哪个分支做，先给出方案，等我确认。"

policy:
  allow_implicit_invocation: false
EOF
```

- [ ] 在 `skills-manager` 中刷新并建立软链到 `~/.gemini/config/skills/mobile-git-flow` 与 `~/.codex/skills/mobile-git-flow`（或手动 `ln -s`）。

- [ ] **还原 `chat-psychology`**（源目录：[chat-psychology/](chat-psychology/)，含 `SKILL.md` 及 `references/attachment-styles.md`、`references/voss-techniques.md` 两份 MIT 心理学参考库，可离线完整恢复）：

```bash
mkdir -p ~/.gemini/config/skills
cp -R "/Users/panruiqi/develop/daily/Today-I-Learned/03_知识资产/工作SOP/chat-psychology" \
   ~/.gemini/config/skills/chat-psychology
```

> **注意**：若新机同时使用 Codex 等其他 Agent 并希望共用，可改为拷到 `~/.agents/skills/chat-psychology`；遵循“单一安装源”原则二选一即可，不要在两处重复存放。

---

## 四、附录：配套提效插件速查

仅记录与上述工作流强相关的 3 个插件来源与安装入口，具体配置以各自仓库 README 为准：

| 插件 | 适用客户端 | 核心作用 | 仓库地址 | 安装命令 / 入口 |
| --- | --- | --- | --- | --- |
| `agy-fast` | Antigravity | 批量搜索、原子多文件编辑、并发检查、会话快照降延迟（Node >= 20） | https://github.com/INK-Q/agy-fast | `curl -fsSL https://raw.githubusercontent.com/INK-Q/agy-fast/main/install.sh \| sh` 或 `npx -y agy-fast install` |
| `agy-powertools` | Antigravity | UI 增强、会话分支（`branch-session`）、上下文与额度监控 | https://github.com/WhiteBr1ck/agy-powertools | 克隆仓库后按 `README` / `docs/INSTALL_AGENT.md` 运行 `sh ./install.sh` |
| `claude-mem` | Claude Code | 跨会话持久化工作记忆 | https://github.com/thedotmack/claude-mem | Claude Code 中添加 marketplace `thedotmack/claude-mem` 并安装 `claude-mem@thedotmack` |

---

## 五、维护约定

1. **单一安装源**：同一套 Skill（特别是 `mattpocock-skills` 和 `perfetto`）在同一个工具下只留一个来源，避免重复触发与版本漂移。
2. **私有 / 自建 Skill 改完顺手回写备份**：更新了本机 `~/.agents/skills/flutter-jank/SKILL.md`、`~/.skills-manager/skills/mobile-git-flow/SKILL.md` 或 `~/.gemini/config/skills/chat-psychology/` 后，同步覆盖同目录的 [flutter-jank-SKILL.md](flutter-jank-SKILL.md) / [mobile-git-flow-SKILL.md](mobile-git-flow-SKILL.md) / [chat-psychology/](chat-psychology/)。
3. **只维护一份清单**：新增高频工作 Skill 或淘汰旧 Skill 时直接改本文档，不再另开零散笔记；新机入职/配环境时从 [Android 入职 SOP](Android入职SOP.md) 跳过来按清单勾选即可。

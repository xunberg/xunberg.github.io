# Agent 平台改造实录 —— 一个生产型 Agent Harness 的改造手记（对外技术博客系列）

全系列规划八篇，八篇都已成文，约 7.5 万字（含 21 张 Mermaid 图源码）。全部基于真实项目复盘，已按 `../share/00-writing-rules.md` 的三层脱敏规则处理（系统名/工具名/业务场景抽象、数值区间化、技术指标保留）。

**定位**：模型外围运行时层——Agent Harness（agent 循环、工具调用协议、上下文与能力供给、沙箱执行、状态恢复）——的生产化工程。这里的题目不是让模型变强，而是让夹具层能上线、能运维、能长大。

**建议标签**：`Agent Harness` · `Agent Infrastructure` · `LLM Runtime` · `Context Engineering`

## 系列结构（从模型身边一圈圈长出去，直到整个平台）

八篇对应 Harness 的八层概念，与业界标杆（Claude Code / Codex 的公开工程概念）可逐一对照：

| # | 分层 | 标题 | 文件 | Harness 概念锚点 | 状态 |
| --- | --- | --- | --- | --- | --- |
| 01 | 能力供给 | 900 个技能怎么进一个 Agent：一个能力供给体系的完整演进 | `01-skill-supply-system.md` | Claude Agent Skills（SKILL.md 渐进披露）/ MCP 工具面 | ✅ 含 5 图 |
| 02 | 状态与账本 | 两场分离：把一个能跑的 Agent 拆成能运维的平台 | `02-two-separations.md` | sessions / resume / 会话持久化与压缩边界 | ✅ 含 2 图 |
| 03 | 行动协议 | 每轮都失败的会话，和中途断掉的参数：tool_call 的两类协议故障 | `03-tool-call-ghost-failures.md` | agent loop 核心、工具调用协议完整性 | ✅ 含 2 图 |
| 04 | 执行环境 | 沙箱是一组契约：每用户一台虚拟机 | `04-sandbox-contracts.md` | sandbox（Seatbelt/landlock 级隔离）、permission modes | ✅ 含 4 图 |
| 05 | 监督交互 | 等人不是故障：把"向用户提问"做成一等协议 | `05-waiting-protocol.md` | approval policy（untrusted/on-request/never）、plan mode、interrupt | ✅ 含 2 图 |
| 06 | 上下文纵深 | 给 Agent 装记忆，我们返工了三次 | `06-memory-rework.md` | CLAUDE.md / AGENTS.md、跨会话记忆 | ✅ 含 2 图 |
| 07 | 运行时自身 | 保护逻辑停住了平台：事件循环被堵住，巡检把还在输出的轮次判死 | `07-frozen-loop-and-false-death.md` | 崩溃恢复、长驻服务的容错与自持 | ✅ 含 2 图 |
| 08 | 收官 | 还没解决的八个问题，和一份生产型 Harness 检查清单 | `08-checklist-and-open-problems.md` | 生产化 checklists 的平台工程版 | ✅ 含 2 图 |

叙事弧：**01 模型知道什么 → 02 对话留下什么 → 03 它怎么行动 → 04 行动落在哪 → 05 谁来纠偏 → 06 跨会话记得什么 → 07 平台怎么活 → 08 清单。**

## 与 share/ 系列的区分

| | `../share/`（Agent 生产化手记，8 篇） | `blog/`（本系列，8 篇） |
| --- | --- | --- |
| 定位 | 方法论科普，观点驱动 | 工程深潜，第一性原理推导 |
| 单篇体量 | 约 2000–2800 字（5–7 分钟） | 约 7700–12000 字（19–30 分钟） |
| 读者 | 产品/泛技术读者 | 后端/平台/Agent 工程师 |
| 内容颗粒 | 原则 + 少量案例 | 完整演进史 + 深潜走读 + 代价清单 |
| 结构 | 叙事短文 | 引子 → 第一性主线 → 深潜走读 → 代价与未解决 → 收束原则 |

同一素材两套写法，可先后发布互不冲突（share 打认知，blog 收工程师读者）。

## 每篇的固定结构

1. 引子（一个真实数字对比或事故现场）
2. 第一性主线（从物理/协议约束推演方案，含弯路与被回滚的重构）
3. 深潜走读（一次真实调用/事故的逐站/逐秒还原）
4. 代价与未解决的问题（诚实清单，非编造）
5. 收束（可迁移原则 + 篇间交接）

## 图表（Mermaid，已完成 21 张）

| 图 | 类型 | 位置 | 说明 |
| --- | --- | --- | --- |
| 1–5 | flowchart ×4 / sequence ×1 | 01 | 供给全景、三次搬家、两层路由与权限门、检索四代、select 六站时序 |
| 6–7 | flowchart ×1 / sequence ×1 | 02 | 两场分离终态、断线重连 resume 时序 |
| 8–9 | flowchart ×1 / sequence ×1 | 03 | 修复输出成为下一轮输入、新轮次开头补配对 |
| 10–13 | flowchart ×2 / state ×1 / sequence ×1 | 04 | 沙箱四代形态、存储迁移与双存储边界、三级休眠状态机、execute 六道工序时序 |
| 14–15 | flowchart ×1 / sequence ×1 | 07 | flush 堵住事件循环、kill -9 后的判死时序 |
| 16–17 | flowchart ×1 / sequence ×1 | 05 | 等待的两种持有方式、一张表单跨两天的时序 |
| 18–19 | flowchart ×1 / sequence ×1 | 06 | 记忆三次返工、一轮对话的读写环流 |
| 20–21 | flowchart ×2 | 08 | 生产化循环、八维检查清单 |

均为 Mermaid 标准语法，GitHub、GitLab、语雀、Notion、多数博客平台可直接渲染。

## 建议发布顺序

按篇号 01 → 08 顺序发布，每篇结尾有下一篇预告句，独立可读、连续更佳。01 以"900 技能 vs 38 行菜单"数字对比开场，传播性最强，适合开篇。

## 发布前自查

```bash
# 敏感词（share/00-writing-rules.md 的清单 + 本系列补充）
grep -nE '公司名|产品名|内部代号|civia|mega|megarobo|workflow|生物|抗体|类器官|labillion|langfuse|nexus|organoid|antibod|IC50' 0*.md

# 跨篇引用一致性（第 X 篇引用是否与篇号一致）
grep -n "第[一二三四五六七八]篇\|0[1-8] 篇" 0*.md
```

第一条应零命中；第二条逐条人工核对指向。每篇页脚已带统一脱敏声明。

## 待办（可选增强）

- 每篇一张 1200×630 分享图：核心数字可用「900 / 38」「1.44s」「P90 55s」「第 3 个补丁」「600 秒关机」「254KB」「25–40s」
- 万字长文（01/04）发布到支持目录的平台时加小节目录

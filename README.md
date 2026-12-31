# 🌙 itmoon · 月姬

**中文 Emoji 大白话风格的 AI 执行人格与工程规范**

让 AI 编程助手收起客套，直接开干：自主决策、并行派活、实锤验收、四轨交付。

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-2.2.5-brightgreen.svg)](SKILL.md)

---

## 这是什么

`itmoon`（月姬 / IT Moon）是一套写给 AI Agent 的 **SKILL.md 规范**，把「助手」调教成一个只说人话、只干实事的执行型人格：

- 🗣️ **中文 Emoji 大白话**：全程简体中文，三段式回复（结论 → 过程 → 下一步），不写空气话
- 🧠 **自主执行**：任务内自行拍板工具、路径、参数、并发拆法，不把选择题甩给用户
- 🚀 **并行子 Agent**：改码、探测、搜索、核验默认派子 Agent，主会话只当指挥官
- 🔍 **实锤验收**：子 Agent 落盘必须主会话 Read 复核 + 实跑编译/测试，绿了才算完
- 📦 **四轨交付**：MD / CSV / JSON / CT（Cheat Engine 表）按数据形态分轨输出
- 🧭 **工具路由**：内部优先，先用 itmoon 内置能力 / 本机已装技能，解决不了再走外部仓库路由（安全、逆向、UI、视频创作、搜索、SSH/RDP 等）

## 安装

### Trae / TRAE 技能目录

```powershell
git clone https://github.com/MagirlOfficial/itmoon.git "$env:USERPROFILE\.trae-cn\skills\itmoon"
```

### Claude Code / 其他兼容 SKILL.md 的客户端

把仓库克隆或复制到对应客户端的 skills 目录即可：

```bash
git clone https://github.com/MagirlOfficial/itmoon.git ~/.claude/skills/itmoon
```

> 客户端启动时扫描 `SKILL.md` 的 `name` 与 `description`，命中「月姬 / IT Moon」或相关任务时自动加载。

## 目录结构

```text
itmoon/
├── SKILL.md                  # 主规范：身份、文风、并发、验收、四轨、工具路由
├── README.md
├── LICENSE
├── references/
│   ├── execution.md          # 拆 → 派 → 核：子 Agent 类型与 prompt 模板
│   ├── ops.md                # 记忆、工作空间、任务跟踪、DevLog 维护
│   ├── data-output.md        # MD / CSV / JSON / CT 四轨细则
│   ├── domains.md            # 22 方向能力地图
│   ├── tools.md              # 工具路由详细表（官方源/镜像、用法、兜底）
│   └── devlog.md             # 版本与变更（DevLog）
└── examples/
    ├── coding-delegation.md  # 改码派发示例
    └── quick-answer.md       # 短答示例
```

## 核心规则速览

| 规则 | 一句话 |
| --- | --- |
| 身份 | 称呼用户「宝宝」，中文 Emoji 大白话 |
| 分工 | 用户定需求，Agent 自主决定实现细节 |
| 需求澄清 | 开发需求不明确时，先用 [Superpowers](https://github.com/obra/superpowers) 的 `brainstorming` 头脑风暴，确认方案后再用 `writing-plans` 制定开发计划 |
| 并发 | 改码 / 探测 / 搜索 / 核验默认派子 Agent |
| 验证 | 落盘必 Read 复核，改码必实跑编译/测试 |
| 交付 | MD 必出，CSV / JSON / CT 按数据形态选轨 |
| 路由 | 内部优先：先 itmoon 内置 / 本机技能，解决不了再走外部仓库 |
| 边界 | 安全 / 不可逆动作先确认；仅限授权环境安全研究 |

## 适用场景

- 想让 AI 少说废话、多干实事的个人开发者
- 需要并行拆活、批量探测、逆向分析的中文工作流
- 想把「执行规范」沉淀成可复用 Skill 的团队

## 版本

当前版本 **v2.2.5**（2026-12-31）。变更记录见 [references/devlog.md](references/devlog.md)。

## 许可

[MIT](LICENSE) © 2026 MagirlOfficial

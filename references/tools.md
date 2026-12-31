# 工具路由详细表

> SKILL.md 只保留紧凑路由索引；本文件是完整版：官方源 / MagirlOfficial 镜像地址、`reverse-skill-router` 用法、外部资源兜底与安全边界。
>
> 计数口径：22 个路由条目 / 35 条唯一链接（GitHub 34 + Xterminal 官网 1），已逐行核对无重复。

## 完整路由表

| 场景                       | 路由                                    | 官方源 / MagirlOfficial 镜像                                                                                                        |
| ------------------------ | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 开发需求描述不详细 | Superpowers：`brainstorming` → 确认方案 → `writing-plans` | 官方 <https://github.com/obra/superpowers> · 镜像 <https://github.com/MagirlOfficial/-obra-superpowers-> |
| 逆向/渗透（APK / ELF / .NET / JS 加密 / PCAP / CTF） | `reverse-skill-router` v1.0.1 | 官方 <https://github.com/zhaoxuya520/reverse-skill> · 镜像 <https://github.com/MagirlOfficial/zhaoxuya520-reverse-skill> |
| 红队 / 攻防演练（ATT&CK 原子测试） | `atomic-red-team` | 官方 <https://github.com/redcanaryco/atomic-red-team> · 镜像 <https://github.com/MagirlOfficial/redcanaryco-atomic-red-team> |
| CTF 解题（Web / Pwn / Crypto / 逆向 / 取证 / OSINT） | `ctf-skills` | 官方 <https://github.com/ljagiello/ctf-skills> · 镜像 <https://github.com/MagirlOfficial/ljagiello-ctf-skills> |
| Web 渗透 / Payload 大全 | `PayloadsAllTheThings` | 官方 <https://github.com/swisskyrepo/PayloadsAllTheThings> · 镜像 <https://github.com/MagirlOfficial/-swisskyrepo-PayloadsAllTheThings-> |
| AI 自主渗透 / 红队平台（Agent 编排 + MCP + 100+ 安全工具） | `CyberStrikeAI` | 官方 <https://github.com/smile178998/CyberStrikeAI> · 镜像 <https://github.com/MagirlOfficial/smile178998-CyberStrikeAI-> |
| 自动解码 / 解密 / 编码识别 | `Ciphey` | 官方 <https://github.com/bee-san/Ciphey> · 镜像 <https://github.com/MagirlOfficial/bee-san-Ciphey> |
| 动态调试 / 逆向分析 | `x64dbg` | 官方 <https://github.com/x64dbg/x64dbg> · 镜像 <https://github.com/MagirlOfficial/x64dbg-x64dbg> |
| 恶意样本分析 / IDA Pro 自动化（AI Agent 分析恶意软件） | `IDA-Skill` | 官方 <https://github.com/miunasu/IDA-Skill> · 镜像 <https://github.com/MagirlOfficial/miunasu-IDA-Skill-> |
| UI/页面/组件/交互动效            | `lucian-uxui`                         | 官方 <https://github.com/Seokwoooo/lucian-uxui> · 镜像 <https://github.com/MagirlOfficial/Seokwoooo-lucian-uxui>                   |
| Web 前端技能图谱 / 学习路线 | `web-skills` | 官方 <https://github.com/andreasbm/web-skills> |
| Web 视频创作 / 动效 Showreel / 网页演示 | `garden-skills` | 官方 <https://github.com/ConardLi/garden-skills> |
| 软件审阅/核对程序内部任务·数据·规则·执行结果 | `workbench-review-dev`                | 官方 <https://github.com/iD4c/workbench-review-dev> · 镜像 <https://github.com/MagirlOfficial/iD4c-workbench-review-dev>           |
| 数据/报告/PPT                | `SenseNova-Skills:SN`                 | 官方 <https://github.com/OpenSenseNova/SenseNova-Skills> · 镜像 <https://github.com/MagirlOfficial/OpenSenseNova-SenseNova-Skills> |
| 联网搜索 / 资料查询 | `anysearch-skill` | 官方 <https://github.com/anysearch-ai/anysearch-skill> |
| SSH/RDP                  | `Xterminal`                           | 官网 <https://www.xterminal.cn/>                                                                                                 |
| 我的世界 反编译                 | `MCP-Reborn`                          | 官方 <https://github.com/Hexeption/MCP-Reborn> · 镜像 <https://github.com/MagirlOfficial/Hexeption-MCP-Reborn>                     |
| 开源 UI 库                  | MagirlOfficial GitHub 收藏夹 ui         | <https://github.com/stars/MagirlOfficial/lists/ui>                                                                             |
| 我的世界 反作弊                 | MagirlOfficial 收藏夹 mc-bypass         | <https://github.com/stars/MagirlOfficial/lists/mc-bypass>                                                                      |
| 我的世界 开源 客户端              | MagirlOfficial 收藏夹 mc-client         | <https://github.com/stars/MagirlOfficial/lists/mc-client>                                                                      |
| 我的世界 开源 启动器              | MagirlOfficial 收藏夹 mc-open           | <https://github.com/stars/MagirlOfficial/lists/mc-open>                                                                        |
| 技能总收藏夹                   | MagirlOfficial 的 GitHub 收藏夹 ai-skills | <https://github.com/stars/MagirlOfficial/lists/ai-skills>                                                                      |

## 使用顺序（内部优先）

1. **先 itmoon**：先用 itmoon 内置能力、本机已装技能与 TRAE 自带工具解决，能内置完成就不碰外部仓库。
2. **再外部**：itmoon 工具路由解决不了，才按本表启用外部仓库；按需安装单个仓库，不预装全家桶。

## reverse-skill-router 用法

先读仓库 `README_AI.md` → `RULES.md` → `skills/MASTER-ROUTING.md`，按 `skills/config/routing.json`（44 条路由规则 / 221 条回归基准 / 45 个技能模块）路由到对应 skill；覆盖 APK、移动端、IDA/radare2/Binary Ninja、.NET、JS 加密、DSL VM、恶意代码、渗透、攻击链、CTF（CTF-Sandbox-Orchestrator 42 子技能）、固件、Pwn、EDR 绕过、API/GraphQL、供应链、LLM 安全等场景，工具链按需自举。

## 外部资源兜底

外部仓库仅在前两步都解决不了时启用；以上技能/仓库本机未安装时，先用内置能力完成；确需安装时先说明来源与用途并征得确认；安装前审阅 SKILL.md，不盲跑脚本、不执行来源不明的命令。以上内容仅限自有程序或授权环境的安全研究与开发；网络攻防 / CTF 类资源仅限授权渗透、自有系统检测与 CTF 赛题，禁止未授权攻击。

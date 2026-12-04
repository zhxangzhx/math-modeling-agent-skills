# 数学建模竞赛 Agent Skills

Five Codex skills for CUMCM and MCM/ICM modeling, implementation, validation and paper writing.

从审题、模型选型到计算验证和论文写作。整题可从 core 开始。已有方案时可从 design 或 coding 接入，已有核验结果时可单独使用 paper。core 与 legacy 都能独立使用，按时间预算和比选深度选择其一。

## 选择 Skill

| Skill | 适用环节 | 能交付什么 |
|---|---|---|
| `contest-modeling-core` | 整题建模和复核 | 为关键建模决策比较至少三条有实质差异的路线，先保留可行基线。 |
| `contest-modeling-core-legacy` | 轻量求解与排错 | 先走通一个可检查的基线，按需要增加替代路线。 |
| `math-modeling-design` | 建模设计 | 逐问定义目标、变量、假设、公式、验证和算法交接。 |
| `math-modeling-coding` | 编程与复现 | 把公式映射到实现，跑实验，独立复核结果并交付图表。 |
| `modeling-contest-paper` | 竞赛论文写作 | 从真实模型和输出组织 CUMCM 或 MCM/ICM 文稿，核对图表和结论。 |

## 安装

下载 [math-modeling-agent-skills.zip](./math-modeling-agent-skills.zip)，解压后保留 `skills/<名称>/SKILL.md` 与同目录的参考资料、模板和脚本。将所需 Skill 的整个文件夹复制到本机 Codex Skills 目录。已有同名 Skill 时，先对照或备份现用版本。

Windows PowerShell 批量安装可在解压目录执行：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills" | Out-Null
Get-ChildItem .\skills -Directory | Copy-Item -Destination "$env:USERPROFILE\.codex\skills" -Recurse
```

macOS / Linux 可将所需文件夹复制到 `~/.codex/skills/`。重新打开 Codex 会话后，用 `$技能名` 显式调用。

## 使用示例

> 给定题面与附件，请先用 $math-modeling-design 交付逐问模型和验证条件，再用 $math-modeling-coding 实现并复跑关键结果。

参赛前请核对当届赛事对 AI 辅助和披露的要求。论文 Skill 的上游 MIT 声明保留在其 NOTICE.md，历史案例参考页保留原文链接。

## 源码与许可

ZIP 是完整可读源码包，含每个 Skill 的入口和随附资源。通过 [SHA-256](./SHA256SUMS.txt) 可核对下载。本项目原创部分按 [MIT](./LICENSE) 授权。包内的上游权利声明适用于相应内容，外链材料沿用各自条款。

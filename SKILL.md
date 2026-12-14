---
name: cheat-on-content
description: "内容创作校准工作流总入口。按账号和任务分派选题、脚本评分、发前预测、发布登记、复盘和规则升级。仅用于这套内容体系。"
allowed-tools: Bash(*), Read, Write, Edit, Grep, Glob, Skill, mcp__llm-chat__chat
---

原版参数提示 `[draft-path] [— mode: cold-start|calibration]`

# Cheat on Content

按用户要的结果选择下方入口。已有项目先确定目标账号、目录和当前规则。优先使用明确给出的稿件、数据与约束，已知信息不用重复询问。只读任务不初始化、不迁移、不写状态。多阶段委托可在同一轮依次完成各段，只有依赖缺失的环节需要暂停。

| 目标 | 技能 |
|---|---|
| 建立档案或迁移现有状态 | [初始化](skills/cheat-init/SKILL.md) · [迁移](skills/cheat-migrate/SKILL.md) |
| 分析对标样本或补充热点 | [对标](skills/cheat-learn-from/SKILL.md) · [热点](skills/cheat-trends/SKILL.md) |
| 生成新选题、写稿，或从已有池排序 | [选题与草稿](skills/cheat-seed/SKILL.md) · [候选推荐](skills/cheat-recommend/SKILL.md) |
| 读稿评分、发前预测 | [评分](skills/cheat-score/SKILL.md) · [预测](skills/cheat-predict/SKILL.md) |
| 记录实际拍摄和已发布事实 | [已拍](skills/cheat-shoot/SKILL.md) · [已发](skills/cheat-publish/SKILL.md) |
| 查询进度、分析实绩或修订规则 | [状态](skills/cheat-status/SKILL.md) · [复盘](skills/cheat-retro/SKILL.md) · [校准](skills/cheat-bump/SKILL.md) |

## 日常工作

- 直接选题、改稿、普通评分、样本分析和规则试算可单独进行。无需命令参数或预先建档。没有公式时可做定性判断，不造综合分；缺少平台数据时标明缺失范围。需要精简结果时只给关键答案。
- 读取现有账号规则和用户指定资料即可。多账号不可混用样本。历史偏好按当时的项目和时间理解。只在影响执行时按 [状态约定](shared-references/state-management.md) 核对状态。项目不采用默认结构时按实际路径处理。
- 登记发布仅记录已经发生的事实。按账号、平台和作品 ID 去重，区分拍摄与发布。排期可参考 [库存规则](shared-references/cadence-protocol.md)，队列颜色不妨碍查询或给建议。自动执行、发送、上传私有稿件及启用日志各自需要授权。

## 正式校准

1. [盲预测](shared-references/blind-prediction-protocol.md) 必须先于实际表现。独立盲评只在可用且获准的新上下文执行，输入限稿件和无实绩的评分规则。已见结果可做回顾分析或标明 reconstructed，不能标成事前预测。保留每版预测原文，复盘追加并比对旧段。
2. 只有符合项目口径的独立样本才计入校准。缺失、估算、事后重建、重复回收不可当作新增盲测。分开记录早期与到期窗口。正式改公式按 [升级验证](shared-references/bump-validation-protocol.md) 完整重评，检查排序与跨模型复核。条件不足仍给提案，保留原版本。
3. [观察整理](shared-references/observation-lifecycle.md) 区分有效、待证、被推翻或已吸收的观察。保留可恢复历史，证据归入 memo，盲评白名单不得夹带实绩。没有可靠备份时不做不可逆清理。
4. 按实际宿主选择可用工具，其他宿主的命令和 hook 只有验证后才报告有效。用户选择的数据范围和不可变记录优先于示例与可选配置。

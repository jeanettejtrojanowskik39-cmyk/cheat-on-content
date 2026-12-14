---
name: cheat-init
description: "首次为内容账号建立评分、预测与复盘档案。已有项目先核对状态，避免重新初始化。"
allowed-tools: Bash(*), Read, Write, Edit, Glob, WebFetch, Skill
---

原版参数提示 `[— form: opinion-video|long-essay|short-text|podcast]`

# 新建内容项目

只在用户要建档时执行。普通选题、评分、复盘分析无需初始化。先核对项目根和账号。已有 .cheat-state.json 时先复用，版本差异参考 [迁移登记表](../../migrations/registry.md)。有历史文件但缺状态时先核对能恢复的部分，保留原件，不重置。涉及覆盖时先确定具体范围和回退方法。

## 用已有信息确定配置

优先从当前材料提取内容形态、时长、发布频率、回收方式与候选池。仅缺少会改变结果的输入时合并提问。未定频率使用灵活模式，尚未授权接入时用手工回收。对标导入、适配器、钩子、自动报告和使用日志均独立可选。回车或未回复不构成启用许可。

- 使用 [完整状态示例](../../shared-references/state-management.md) 的字段与类型，版本以迁移登记表为准。content_form 取 opinion-video、long-essay、short-text、podcast、tutorial-builder、other 或 mixed。用实际或约定的 typical_duration_seconds，target_publish_cadence_days 为天数或 null，initialized_at 使用带时区的实际 ISO 时间。非观点视频使用该起始规则时标明 rubric_form_mismatch。
- 新项目按实际情况初始化。未有有效前瞻样本时 calibration_samples 和 calibration_samples_at_last_bump 为 0，不从发布数估算。baseline_plays 无数据时为 null。enabled_perf_adapters 只列已验证且已获准使用的适配器。没有选题池时 pool_status 为 none。未安装验证前 hooks_installed 为 false。
- 对标状态由 none 到 pending，再在完成导入后标 imported。不要将对标作品或事后回推当成本账号预测样本。

## 新建与复核

1. 沿用项目结构。标准新项目准备 scripts、predictions、videos、samples 目录，按需用 [工作流](../../templates/workflow.template.md)、[状态页](../../templates/status.template.md)、[写作模式](../../templates/script_patterns.template.md)、[评分备忘](../../templates/rubric-memo.template.md) 建立 WORKFLOW.md、STATUS.md、script_patterns.md 和 rubric-memo.md。依据当前技能约定调整模板中的安装状态和示例，清除未发生的断言。
2. 观点视频可用 [v0 规则](../../starter-rubrics/opinion-video-zero.md)，其他形态优先已有规则，或用 [通用模板](../../templates/rubric_notes.template.md) 建立待校准的 rubric_notes.md。逐项检查盲评输入不含作品实绩。候选池和对标资料按需使用 [候选模板](../../templates/candidates.template.md) 和 [对标模板](../../templates/benchmark.template.md)。
3. 在项目根写入 .cheat-state.json，回读解析 JSON、核对版本、路径、字段类型和占位符。只创建实际需要的文件，不覆盖其他账号。向用户汇总新建、复用和未接入的部分。
4. 若用户要求导入历史，按已授权来源处理。对同一账号和平台的唯一作品建档，保留来源、日期、ID、原稿与已知表现。缺稿标 script_lost，回推标 reconstructed。仅用可比的有效记录求播放中位数。导入失败保留已验证部分，样本数不估填。用户要求对标时继续 [导入对标](../cheat-learn-from/SKILL.md)。
5. 仅在明确要求且宿主支持时安装指定 hook。先核对 [脚本目录](../../hooks/) 和配置范围，保留旧配置，按选定用途合并，日志单独授权。用临时样本验证预测段保护和正常复盘追加，禁止改真实历史做测试。未验证时按人工差异比对处理。

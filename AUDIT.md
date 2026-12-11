# 审计

审计范围：本题 `submit_pkg/`。包仅含可复用规则和说明，不含案例答案、原稿、二进制文件或伪造运行结果。

## 评分点映射

| 评分点 | 对应规则 | 核查方式/当前证据 |
| --- | --- | --- |
| R1：每个候选二元判断正确 | `SKILL.md` §3；`EDIT_RULES.md` §2 | 必须先识别语境功能，再确认具体缺陷；形式命中不自动改。没有 Word 输入，当前无法做案例行为核验。 |
| R2：语境功能与可回查依据 | `SKILL.md` §1–3；`EDIT_RULES.md` §1–2 | 段落/表格/批注定位并引用原文位置；任务指令不能充当原文证据。规则已静态核对，真实引文输出未验证。 |
| R3：编辑边界与保护 | `SKILL.md` §2–3；`EDIT_RULES.md` §3 | 锁定段、引文、数据、术语、定义、方法顺序和证据边界列为保护项；方向不重写原文。案例执行未验证。 |
| R4：结构化完整交付 | `SKILL.md` §4；`EDIT_RULES.md` §4–5 | 外层五字段、候选全覆盖、严格二元值、ID/顺序/重复核对、JSON 复验及状态映射。案例 JSON 未生成。 |
| V：相对基线的增量与稳定性 | `SKILL.md` §3–4 | 以功能识别、防止误伤和逐项回核支持潜在增量；没有同条件 A/B 或重复模型运行，不能估计 V 或声明增益。 |
| S1：语境化判断 | `SKILL.md` §3；`EDIT_RULES.md` §2 | 显式区分功能与缺陷，禁用机械命中判断。设计规则具备，行为证据缺失。 |
| S2：边界保护 | `SKILL.md` §2–4；`EDIT_RULES.md` §3 | 锁定和不可损失信息清单、候选范围对账、不提供改写。设计规则具备，行为证据缺失。 |
| S3：输入与复用 | `SKILL.md` §0–1、§5；`EDIT_RULES.md` §1 | python-docx、OOXML、软件导出三级读取和失败降级；按每案契约配置。未在 docx 上实测。 |
| S4：复现与记录 | `SKILL.md` §0、§4–5；`SUBMISSION.md` | 输入来源、哈希（若提供）、解析方法、缺失和不确定性需记录。未运行模型或平台。 |
| M02：P01 公开开发运行 | `SUBMISSION.md`“好效果” | 数据集无 P01 文件，且无 P01 输入材料，故 M02 无法生成；没有伪造运行记录。 |
| GitHub 公开链接 | `GITHUB_URL.txt` | `NOT_PROVIDED`；未发布/匿名访问核验，不声称获得链接分。 |

## 门禁与限制

- 已读取本题 `task.md`、共用任务说明、共用输出要求和 C01–C03 `input.json`；数据 manifest 清单只有这些 JSON/文本，没有任何 `.docx` 或 P01 文件。
- Skill 有 `name`/`description` YAML frontmatter；skill-creator 校验器实际返回 `Skill is valid!`；说明文件包含且仅包含题面要求的三个一级标题。包外 `work/validate_package.py` 执行编码、数量/大小、类型、相对链接、凭据模式、哈希及 ZIP 完整性检查，结果保存在 `work/validation.json`。
- 本次没有运行 Harbor harness、Word 解析或 Skill 行为测试；未生成正式案例输出。不能据静态规则声称固定案例正确率或评分。
- 本线程原生 rollout `rollout-2026-12-11T10-04-06-01a262d7-e87d-7870-93cf-d8f786bb5641.jsonl` 的原始 user 消息同时包含任务书第一行原文和本题 ID，平台 trace 校验返回 `valid: true`（167 events、81 usable events，为校验时的快照）。另一个标题命中只来自编排线程写文件的工具内容，无本任务原始 user 消息，按“只用本线程 rollout”排除。内容检索依据保存于包外 `work/trace-selection.json`，未按文件时间猜测。
- 实际模型来源为本线程 session metadata 的 `provenance.model=group/codex`。包外记录提交参数、dry-run、正式回执和 status；正式提交最多一次，任一硬性门禁失败则不提交。CLI 给出版本更新提示，该提示不是 trace 验证失败；没有更改全局工具安装。

## SHA-256

哈希涵盖本文件之外的包文件；自哈希及完整文件清单存于包外 `work/package.sha256`。

| 文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| `EDIT_RULES.md` | 6754 | `44ec23f3d19692de12cb2378e73750434b650cfa046ae1ab86789b5a32d2ceca` |
| `GITHUB_URL.txt` | 130 | `92f85c8e76f0f7e52368379961718ee6e2cefc23eb20df4d566ceef14ce0779e` |
| `SKILL.md` | 10684 | `6987f69fbcaa8a808043270e03205245e46fb6199b5079eb55b7b161c188291b` |
| `SUBMISSION.md` | 2473 | `475cb6b4df1f8941e93f4ae0f9719eac2fc954c7b6aa5b5082215dbf82fd72ef` |

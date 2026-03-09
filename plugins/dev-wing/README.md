# Dev Wing 研发之翼

基于 GitHub SDD（Spec-Driven Development）流程的研发助手插件，用于需求、方案、测试与代码各阶段的评审与产出规范。

## 规则（Constitution）

- **代码规范** `rules/coding-standards.mdc`：命名、格式、注释与基础安全，全流程生效。
- **文档规范** `rules/documentation-standards.mdc`：PRD、技术方案、接口与 README 的格式与必填章节。

## 技能（按 SDD 阶段）

| 阶段 | 技能 | 用途 |
|------|------|------|
| Phase 1 Specify | 需求评审、需求澄清 | 评审/澄清 PRD 与需求文档 |
| Phase 2 Plan | 编写技术方案、技术方案评审 | 产出与评审技术方案 |
| Phase 3 Tasks | 任务拆分 | 将方案拆为可执行任务 |
| Plan↔Implement | 测试用例评审 | 评审测试覆盖与场景 |
| Phase 4 Implement | 代码评审 | PR 前代码质量把关 |
| 辅助 | 规范一致性检查 | 需求↔方案↔实现一致性 |

## 使用

在 Cursor 中安装本插件后，规则自动生效；在 Chat 中按阶段 @ 对应技能或说明「做需求评审」「写技术方案」等即可。

# agent-skills-technical-design-doc

技术方案文档技能，安装标识为 `technical-design-doc`。适用于新方案评审、现有实现说明和实施复盘。可直接消费需求说明、已有文档、代码、日志和测试记录，按手头证据逐步形成文档。

## 工作流

明确文档范围 → 判断问题的影响与技术归属 → 按维度对照候选方案 → 说明选定方案及落地状态 → 复盘实施问题 → 按优先级配图并核对验收。

常见技术归属包括开发语言与运行时、库与框架、系统原生 API、应用架构、数据与协议、构建部署、外部服务与设备。跨层问题分别写清现象、成因和修复所在层。

按阅读场景选择版型。相同维度的简短选型用表格横向对照，条件和依据较多时用分组列表。线性操作用编号步骤，判断分支和恢复过程用流程图。选型后用短段落交代取舍。主问题和实施问题需要分级时分别评级，并据此确定需要说明的正常路径、失败分支和恢复结果。

## 文件组织

- [技能入口](skills/technical-design-doc/SKILL.md)负责识别任务、调度参考和核对交付。
- [版式模板](skills/technical-design-doc/references/layout.md)用于起草和重排完整文档。
- [技术场景与示例](skills/technical-design-doc/references/scenarios.md)用于技术分类、选型和流程图参考。
- [接口与协议设计](skills/technical-design-doc/references/interface-protocol.md)用于按需展开接口契约、交互时序和版本兼容。
- [迁移、切换与回滚](skills/technical-design-doc/references/migration-rollout.md)用于按需展开迁移顺序、放行条件和恢复路径。

## 本地安装

在本目录运行以下命令查看技能，并安装到 Codex。

```sh
npx skills add . --list
npx skills add . --skill technical-design-doc -a codex
```

也可以将 `skills/technical-design-doc/` 放到目标宿主的技能目录。技能本身使用 Markdown 和 Mermaid，相对链接随技能目录一起使用。

调用示例

> 使用 $technical-design-doc 重排这份技术方案。按维度对照备选方案，分别给主问题和实施问题评级，补齐需要的流程图。

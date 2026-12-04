# .agents

## 介绍

.agents/文件夹规范（AGENTS-1 Spec）由 Agentic AI 基金会维护，托管在 Linux 基金会下，目标是定义一个所有 AI 编码工具都能理解的通用配置标准。

- **归属方**：Agentic AI 基金会 / Linux 基金会
- **定位**：工具无关的 Agent 配置标准
- **Skills 格式**：SKILL.yaml（纯 YAML）
- **成熟度**：规范制定中（Work In Progress）
- **跨工具支持**：设计目标是所有 AI Agent 工具

## .agents 文件夹目录结构详解

```sh
agents/
├── manifest.yaml          # 必需：配置注册表，声明所有可用配置
├── prompts/               # 必需：指令提示
│   ├── base.md            # 通用 Agent 指令
│   ├── project.md         # 项目专属指令
│   └── snippets/          # 模块化指令片段
├── modes/                 # 必需：行为模式（类似 .claude/agents/）
│   ├── plan.md            # 规划模式
│   ├── code.md            # 编码模式
│   └── review.md          # 审查模式
├── policies/              # 必需：安全策略和能力约束
├── skills/                # 必需：技能定义（遵循 Agent Skills 规范）
│   └── <name>/
│       └── SKILL.yaml     # YAML 格式技能定义
├── scopes/                # 必需：路径级覆盖（Monorepo 支持）
├── profiles/              # 必需：命名配置叠加（dev/ci/staging）
├── schemas/               # 必需：JSON Schema 校验
└── state/                 # 本地状态（不提交 git）
    ├── .gitignore
    └── state.yaml
```

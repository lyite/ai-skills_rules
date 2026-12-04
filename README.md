# SKILLS & RULES & AGENTS

## .agents

### 介绍

.agents/文件夹规范（AGENTS-1 Spec）由 Agentic AI 基金会维护，托管在 Linux 基金会下，目标是定义一个所有 AI 编码工具都能理解的通用配置标准。

- **归属方**：Agentic AI 基金会 / Linux 基金会
- **定位**：工具无关的 Agent 配置标准
- **Skills 格式**：SKILL.yaml（纯 YAML）
- **成熟度**：规范制定中（Work In Progress）
- **跨工具支持**：设计目标是所有 AI Agent 工具

### .agents 文件夹目录结构详解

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

## Skill

- [研发场景十大热门 Skill 推荐](https://docs.trae.cn/ide_top-10-recommended-skills-for-development-scenarios)
  - [前端设计【frontend-design】](https://github.com/anthropics/skills/tree/main/skills/frontend-design)
  - [代码审查（前端）（frontend-code-review）](https://github.com/langgenius/dify/tree/main/.agents/skills/frontend-code-review)
  - [代码审查（通用）（code-reviewer）](https://github.com/google-gemini/gemini-cli/tree/main/.gemini/skills/code-reviewer)
  - [网页应用测试（webapp-testing）](https://github.com/anthropics/skills/tree/main/skills/webapp-testing)
- [figma-implement-design](https://github.com/openai/skills/tree/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/figma-implement-design)
- [playwright-skill](https://github.com/lackeyjb/playwright-skill/tree/main/skills/playwright-skill)

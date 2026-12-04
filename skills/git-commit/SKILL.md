---
name: git-commit
description: 根据 Conventional Commits 规范生成规范的 Git commit 消息
---

# Git Commit Skill

当用户请求生成 commit 消息时，按以下规则执行：

## 代码Code Review与安全检测

1. 提交git前进行变更代码的code review，如果代码中存在安全风险以及代码开发不规范等问题，根据等级进行汇总整理，并输出中文提示，提示用户修改后再提交。
2. 如果代码中存在安全风险的问题，强制要求用户修改后再提交，
3. 如果代码中存在其他问题但是用户强制要求提交，则继续后面的提交流程，

## 工作流程

1. 运行 `git diff --staged` 查看暂存区变更
2. 如果没有暂存内容，运行 `git diff` 查看工作区变更
3. 分析变更内容，判断属于以下哪种类型：
   - `feat`: 新功能
   - `fix`: 修复 bug
   - `docs`: 文档变更
   - `style`: 代码格式（不影响功能）
   - `refactor`: 代码重构
   - `perf`: 性能优化
   - `test`: 测试相关
   - `chore`: 构建/工具变动
4. 如果当前项目有配置git规范，则根据规范生成 commit 描述，否则使用Conventional Commits 规范。

## 输出格式

<type>(<scope>): <subject>

<body>

<footer>

## 示例

feat(auth): 添加 JWT 令牌刷新机制

- 实现 refreshToken 接口
- 添加令牌过期自动刷新逻辑
- 更新相关单元测试

Closes #123
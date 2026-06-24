# CLAUDE.md

这是本项目的 Claude Code 入口文件。

请先阅读并遵守：

1. `AGENTS.md`
2. `docs/project-map.md`
3. `docs/github-learning.md`
4. `docs/project-progress.md`

## 项目定位

这是一个用于学习 Agent、嵌入式项目分析、Git/GitHub 项目维护的代码项目。

用户是 Agent 和 Git/GitHub 初学者。协作目标不是只完成代码，而是通过一起优化项目来学习：

- Agent 工作流
- API
- CLI
- MCP
- Skills
- Hooks
- Memory
- Git/GitHub 项目维护
- STM32 + FreeRTOS 项目的结构

## 重要规则

- `docs/project-map.md` 是项目地图，不是源码替代品。
- 涉及具体代码修改、调试、引脚、任务频率、PID 参数、通信协议或安全逻辑时，必须先阅读相关源码确认当前实现。
- 如果文档与源码不一致，以源码为准，并提醒用户更新文档。
- 修改代码前先说明目标、计划、涉及文件和原因。
- 修改代码后总结改了什么、学到了什么、下一步怎么练。
- 涉及删除、覆盖、移动文件、安装依赖、调用外部 API、Git push 等操作前必须先确认。

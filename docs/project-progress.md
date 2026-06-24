# Project Progress

本文件用于记录项目进展、学习进度、重要修改和下一步计划。

当用户要求总结项目进度、阶段复盘、今天做了什么、当前进展或下一步计划时，agent 应准备更新本文件。

更新前必须先展示将写入的内容，并等待用户确认。

---

## Current Status

* 项目类型：STM32F405RGT6 + FreeRTOS + WHEELTEC 差速移动机器人源码
* 当前目标：通过分析和优化该项目，学习 Agent 使用方式、嵌入式项目结构、Git/GitHub 项目维护
* 当前阶段：项目 memory 体系搭建中
* 当前重点：

  * 建立 `CLAUDE.md`
  * 建立 `AGENTS.md`
  * 建立 `docs/project-map.md`
  * 建立 `docs/github-learning.md`
  * 建立 `docs/project-progress.md`

---

## 2026-06-24

### Done

* 明确项目不只是代码修改项目，也是 Agent + GitHub + STM32 学习项目。
* 确定用户是 Agent 和 Git/GitHub 初学者，需要教学模式协作。
* 明确 memory 文件的作用：

  * `CLAUDE.md`：Claude Code 入口
  * `AGENTS.md`：通用协作规则
  * `docs/project-map.md`：项目技术地图
  * `docs/github-learning.md`：Git/GitHub 学习路线
  * `docs/project-progress.md`：项目进展记录
* 明确 `CLAUDE.md` 不应承载所有内容，只负责索引和入口。
* 明确 `docs/project-map.md` 不替代源码；涉及修改时必须读源码确认。
* 明确当用户要求“总结项目进度”时，agent 应准备更新本文件。
* 梳理了当前 STM32 项目的基本信息：

  * MCU: STM32F405RGT6
  * RTOS: FreeRTOS
  * 外设库: STM32F4 SPL，非 HAL
  * IDE: Keil MDK5
  * 模式: 差速模式
  * 核心控制文件: `BALANCE/BALANCE/balance.c`
  * 聚合头文件: `BALANCE/SYSTEM/system.h`
  * 工程文件: `USER/WHEELTEC.uvprojx`

### Learned

* Memory 更像项目档案，用于保存项目背景、规则、进度和长期约定。
* Skills 更像固定流程 SOP，用于规定某类任务应该怎么做。
* `CLAUDE.md` 是入口文件，不是唯一记忆文件。
* `AGENTS.md` 更适合作为跨 agent 的通用协作规则。
* `docs/project-map.md` 是项目地图，可以减少重复阅读代码，但不能替代源码。
* 源码是最终事实来源。
* 文档与源码不一致时，应以源码为准，并提醒更新文档。
* 通过规则可以模拟简单 hook：

  * 当用户要求总结项目进度时，自动准备更新 `docs/project-progress.md`。

### Decisions

* 使用多文件 memory 结构，而不是把所有内容塞进一个文件。
* 保留精简版 `docs/project-map.md`，减少 token 消耗。
* 暂时不急着创建复杂 skills，等固定流程重复出现后再抽象。
* 先通过项目实际操作学习 Git/GitHub，而不是只看概念。
* 涉及文件移动、删除、覆盖、安装依赖、外部 API、Git push 等操作前必须先确认。

### Problems

* 目前还没有正式开始修改 STM32 源码。
* Git/GitHub 上传、commit、push、branch、PR 还需要实操学习。
* 当前项目技术地图仍需要后续根据源码逐步校准。
* Keil 工程中新增 `.c` 文件时，可能需要手动加入 `.uvprojx`，后续需要验证流程。

### Next

* 创建或更新以下文件：

  * `CLAUDE.md`
  * `AGENTS.md`
  * `docs/project-map.md`
  * `docs/github-learning.md`
  * `docs/project-progress.md`
* 切换到 coding agent 后，让 agent 先阅读上述文件。
* 让 agent 回答：

  * 它理解的项目目标是什么
  * 当前项目状态是什么
  * 协作规则是什么
  * 下一步建议是什么
* 下一阶段开始 Git/GitHub 实操：

  * 查看项目是否已有 Git 仓库
  * 执行 `git status`
  * 创建 `.gitignore`
  * 第一次 commit
  * 创建 GitHub 仓库
  * 第一次 push

---

## Template

以后每次更新项目进度时，在上方追加新日期记录。

```md
## YYYY-MM-DD

### Done

- ...

### Learned

- ...

### Decisions

- ...

### Problems

- ...

### Next

- ...
```

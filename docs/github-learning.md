# GitHub Learning

用户是 Git/GitHub 初学者。目标：通过本项目学会上传、维护、协作开发 GitHub 项目。

## 当前水平

* 会从 GitHub 下载项目
* 不熟悉上传、commit、push、branch、PR、issue、README 维护

## 教学规则

涉及 Git/GitHub 时，必须按顺序说明：

1. 目的
2. 影响本地还是远程
3. 命令
4. 如何验证
5. 常见错误

不要一次性教太多。每次只推进一个小步骤。

## 学习路线

1. 理解本地文件夹 / Git 仓库 / GitHub 远程仓库
2. `git init` 初始化仓库
3. `.gitignore` 排除不该提交的文件
4. `git status` 查看状态
5. `git add` 暂存改动
6. `git commit` 保存本地版本
7. 创建 GitHub 远程仓库
8. `git remote add origin` 连接远程
9. `git push` 上传到 GitHub
10. 日常流程：status → add → commit → push
11. 分支：branch / switch
12. Pull Request：请求合并
13. Issue：记录任务
14. README：说明项目

## 安全规则

* 提交前必须先看 `git status`
* 推送前必须总结本次改动
* 不要提交 `.env`、token、密码、密钥
* 不要使用 `git push --force`，除非用户明确确认
* 不确定文件是否该提交时，先询问或解释风险

## 常用请求

* “请查看 git status，告诉我当前项目状态”
* “请帮我判断哪些文件应该提交”
* “请帮我写 commit message”
* “请带我完成第一次 push”
* “请帮我把下一步整理成 GitHub issue”
* “请帮我更新 README”

\# Daily Log - 2026.06.04



\## 项目名称



PhyIso-RT：基于飞腾 + Jailhouse 的工业边缘实时安全隔离系统



\---



\## 今日工作目标



根据项目计划，今日主要任务为：



1\. 搭建 GitLab 项目仓库；

2\. 建立项目目录结构；

3\. 编写 README 第一版；

4\. 调研 Phytium-Jailhouse 项目资料；

5\. 确认飞腾开发板基础环境信息获取方案。



\---



\## 今日完成情况



\### 1. GitLab 仓库初始化



完成比赛指定 GitLab 仓库创建，并成功建立项目目录结构：



```text

README.md

docs/

&#x20; board-info.md

&#x20; jailhouse-research.md

&#x20; daily-log-0604.md

scripts/

&#x20; check-env.sh

```



\### 2. README 第一版编写



完成 README 第一版内容编写，主要包括：



\* 项目背景；

\* 项目目标；

\* 技术路线；

\* 系统架构设计；

\* 成员分工；

\* 项目进度安排；

\* 后续开发计划。



\### 3. 成员任务分配



成员A：



\* 确认飞腾开发板型号；

\* 收集 CPU、内核、系统版本等环境信息；

\* 编写 board-info.md。



成员B：



\* 下载并调研 Phytium-Jailhouse；

\* 查找 README、使用手册；

\* 查找 root cell、inmate cell 示例；

\* 编写 jailhouse-research.md。



成员C：



\* 搭建 GitLab 仓库；

\* 编写 README；

\* 整理开发日志；

\* 维护项目文档。



\### 4. 环境调研



查阅项目资料后确定：



\* 优先采用 Phytium-Jailhouse 官方适配版本；

\* 当前阶段不进行复杂功能开发；

\* 优先跑通官方 Jailhouse 示例；

\* 后续在此基础上构建工业边缘实时隔离系统。



\---



\## 当前问题



1\. 尚未确认飞腾开发板具体型号；

2\. 尚未验证当前内核是否满足 Jailhouse 运行要求；

3\. 尚未确认是否存在当前板型对应的 cell 配置文件；

4\. 需要进一步研究 inmate 示例运行流程。



\---



\## 明日计划



1\. 下载并编译 Phytium-Jailhouse；

2\. 尝试加载 Jailhouse 内核模块；

3\. 查找适配当前板型的 cell 配置；

4\. 尝试启动官方 inmate 示例；

5\. 记录编译及运行过程中的问题。



\---



\## 今日总结



今日主要完成项目仓库初始化与文档框架搭建工作，明确了项目技术路线和成员分工，为后续开展 Jailhouse 环境搭建与实时隔离系统开发做好准备。




# Hi there, I'm Sikun Yao (姚思坤) 👋

link: https://quastars.com

**English (Language Intelligence Experimental Class)** @ Guilin University of Technology (2026–2030) · Jointly cultivated by the School of Foreign Studies & College of Information Science and Engineering · Founder & Lead @ **焜星 Quastars**.

I build across **identity & security infrastructure**, **AI agent workflows**, **embedded Linux kernel porting**, and **indie game engineering** — turning ambiguous ideas into reproducible, end-to-end systems.

---

## 🛠 Tech Stack

`Java` `Spring Boot` `Spring Security` `OAuth2 / OIDC` `Python` `TypeScript` `JavaScript` `Vue 3` `Vuetify` `Vite` `Kotlin` `C/C++` `GDScript (Godot 4)` `Flyway` `SQL` `Docker` `Nginx` `Linux Kernel` `LLM Tool Calling / Agent`

---

## 🧩 Selected Projects

| Project | Highlights | Tech Stack | Repo |
| :--- | :--- | :--- | :--- |
| **AegisPassport** — Unified Identity & OAuth2/OIDC Provider `2026.6–11` | *Independent Full-Stack Build* — Enterprise-grade SSO & authorization server featuring OAuth2 consent flow, OIDC asymmetric signing key rotation, RSA transport encryption, sliding-window login throttling, 4-tier access control (Org / Client Policy / `@RequirePermission` AOP RBAC / API Key), `credentials_version` session invalidation, `@Audit` aspect logging, Flyway `V1–V13` migrations, and 21 automated regression test suites. | Java, Spring Boot, Spring Security, OAuth2/OIDC, Vue 3, Vuetify, Flyway, Docker, Nginx | [BackEnd](https://github.com/MartianJ666/AegisPassport-BackEnd) · [FrontEnd](https://github.com/MartianJ666/AegisPassport-FrontEnd) |
| **Multi-Platform App Lightweight Conversion OA System** `2026.10–Present` | *National College Student Innovation & Entrepreneurship Project (Core Architect)* — Deterministic 3-stage `Agent + Skill` pipeline (`Package Metadata Extraction → Capability Identification → Automated RBAC/ABAC Policy Mapping`) converting heterogeneous `APK / IPA / EXE` binaries into lightweight mini-apps without exposing raw binaries to LLM hallucination. | Python, LLM Tool Calling, Agent+Skill Pipeline, RBAC/ABAC | Private (Open-sourcing post-sanitization) |
| **HyperConnectivity** `2026.12` | *Cross-Device / Cross-Service Connectivity Engineering* — Modular interconnection framework designed for low-friction device and service orchestration across heterogeneous environments. | Python, TypeScript, Network Protocols | [Repo](https://github.com/MartianJ666/HyperConnectivity) |
| **Linux 5.15 Kernel Porting & HyperOS 3 Bring-up on UD710** `2026.7–11` | *Embedded Systems & Graphics Bring-up* — Ported upstream Linux 5.15 kernel and HyperOS 3 onto a Unisoc UD710 (PowerVR GPU) tablet originally shipped with kernel 4.14 / Android 9, debugging low-end GPU rendering and compatibility bottlenecks to run heavy 3D workloads. | Linux Kernel (4.14 → 5.15), C, Device Tree, PowerVR GPU, ADB | Private Git |
| **《失谐周期》 (Disharmony Cycle)** `2026.10` | *TapTap Spotlight 21-Day Game Jam (Team Lead & Programmer)* — Led indie team **焜星 Quastars** from concept design and core gameplay programming to official release on TapTap within a 21-day sprint. | Game Engine, Gameplay Architecture, UI/UX | [TapTap](https://www.taptap.cn) |
| **Forever Tomato (别挡我吃番茄！)** `2026.11` | *GitHub Game Off 2026 ("Shift" Theme)* — 2D puzzle-adventure built in Godot 4.4.1 featuring dual-gear arm-extension mechanics, deterministic state transitions, and bilingual documentation. | Godot 4.4.1, GDScript | [Repo](https://github.com/MartianJ666/ForeverTomato) |

---

## 🏗️ Architecture & Engineering Highlights

* **Security & Identity Engineering (`AegisPassport`)**: Built end-to-end authentication infrastructure from scratch rather than relying on black-box auth SaaS. Implemented transport-layer RSA payload encryption, JWT + OAuth2 authorization code flows, multi-provider external login linking, and AOP-driven audit trails backed by 16 backend security/integration test suites and 5 frontend flow tests.
* **Structured AI Agent Workflows**: Focused on making LLM agents deterministic and auditable in enterprise scenarios—decoupling binary static analysis from LLM reasoning via typed `Skill` interfaces and enforcing strict RBAC/ABAC permission boundaries.
* **Low-Level Hardware & Kernel Debugging**: Experienced in reading vendor kernel trees, resolving driver and display/rendering incompatibilities on constrained mobile SoCs, and bridging OS-level constraints for demanding applications.
* **Rapid Prototyping & Team Leadership**: As founder of **焜星 Quastars**, experienced in scoping MVPs under strict 21-to-30-day deadlines, coordinating art/design/code pipelines, and shipping playable builds to public platforms.

---

## 🤔 Self-Evaluation

I prefer building complete, verifiable systems over isolated tutorials or throwaway demos.

Coming from an interdisciplinary background in **Language Intelligence (English × Computer Science)**, I approach software engineering by starting from concrete constraints: *How do we authenticate users safely without trusting the network? How do we let AI agents parse complex binaries without losing deterministic permission control? How do we squeeze modern OS and 3D rendering workloads onto legacy mobile silicon?*

That curiosity has pushed me across the full stack—from designing 13 versions of Flyway database migrations and OAuth2 consent state machines in Spring Boot, to building deterministic Agent pipelines in Python, porting Linux 5.15 kernels on Unisoc hardware, and shipping indie games under tight jam deadlines.

I believe reliable engineering comes from clear responsibility boundaries, honest documentation of known limitations, and continuous local iteration before public release.

If you're interested in **backend security architecture**, **AI agent engineering**, **embedded Linux**, or **indie game development** — feel free to reach out via [quastars.com](https://quastars.com) or open an issue!

Contact Me:  
QQ:3459956697  
E-Mail:3459956697@qq.com/martianj@quastars.com  
[WeChat QR-Code](https://github.com/MartianJ666/MartianJ/blob/main/WeChat.jpg)  
[Bilibili](https://space.bilibili.com/405738368)  
---  

<details>
<summary>📖 中文版本 (点击展开)</summary>

<br>

个人主页：https://quastars.com

我是**桂林理工大学**外国语学院与计算机学院联合培养**英语（英语语言智能实验班）**本科生（2026–2030），也是独立游戏与极客开发团队 **焜星 Quastars** 负责人。

我的工程实践横跨**统一身份认证与后端安全架构**、**AI Agent 确定性工作流**、**嵌入式 Linux 内核移植**与**独立游戏全链路开发**，习惯通过本地高频迭代打磨完整系统，并将可复现的工程结果沉淀为公开代码与文档。

## 🛠 技术栈

`Java` `Spring Boot` `Spring Security` `OAuth2 / OIDC` `Python` `TypeScript` `JavaScript` `Vue 3` `Vuetify` `Vite` `Kotlin` `C/C++` `GDScript (Godot 4)` `Flyway` `SQL` `Docker` `Nginx` `Linux Kernel` `LLM Tool Calling / Agent`

## 🧩 代表项目与工程实践

| 项目 | 核心亮点与个人责任 | 技术栈 | 仓库 / 入口 |
| :--- | :--- | :--- | :--- |
| **AegisPassport** — 企业级统一身份认证与 OAuth2/OIDC 授权中心 `2026.6–11` | **独立全栈开发 · 已完整开源** — 面向多业务系统的统一单点登录与权限中心。实现 OAuth2 授权码与 Consent 同意流、OIDC 非对称密钥签发与轮换、登录凭证 RSA 传输加密、滑动窗口防爆破限流、“组织 / 应用接入策略 / `@RequirePermission` AOP RBAC / 个人 API Key”四层权限控制、`credentials_version` 全端会话强制失效、`@Audit` 异步审计切面、Flyway `V1–V13` 数据库渐进迁移，以及 21 组前后端自动化回归测试套件。 | Java, Spring Boot, Spring Security, OAuth2/OIDC, Vue 3, Vuetify, Flyway, Docker, Nginx | [后端仓库](https://github.com/MartianJ666/AegisPassport-BackEnd) · [前端仓库](https://github.com/MartianJ666/AegisPassport-FrontEnd) |
| **面向多端应用轻量化转换的企业 OA 系统** `2026.10–至今` | **国家级/校级大创项目 · 整体架构与 Agent 核心研发** — 针对异构客户端（`APK / IPA / EXE`）集成难与权限分散痛点，独立设计并实现“包体结构与清单元数据提取 → 能力特征结构化识别 → RBAC/ABAC 权限策略自动映射”三阶段确定性 `Agent + Skill` 流水线，规避大模型直接处理二进制文件的不可控输出。 | Python, LLM Tool Calling, Agent+Skill 编排, RBAC/ABAC | 私有开发（模块收尾脱敏后开源） |
| **HyperConnectivity** `2026.12` | **跨设备与异构服务互联框架** — 探索多端环境下的轻量级连接调度与服务协同架构。 | Python, TypeScript, 网络通信 | [仓库地址](https://github.com/MartianJ666/HyperConnectivity) |
| **展讯 UD710 平台 Linux 5.15 内核移植与系统适配** `2026.7–11` | **嵌入式系统与图形底层调试** — 在出厂搭载 Linux 4.14 与 Android 9 的展讯 UD710（PowerVR GPU）平板硬件上，独立完成 Linux 5.15 内核跨版本移植与系统环境适配，定位并调试低算力 GPU 图形渲染与兼容运行瓶颈，跑通高负载 3D 应用。 | Linux Kernel (4.14 → 5.15), C, 设备树驱动, PowerVR GPU, ADB | 私有 Git |
| **独立游戏《失谐周期》** `2026.10` | **TapTap 聚光灯 21 天创作挑战赛 · 团队负责人与核心程序** — 统筹独立团队 **焜星 Quastars** 需求拆解、分工与版本推进，在 21 天极限周期内完成从玩法原型、核心逻辑编码到 TapTap 平台正式发布。 | 游戏引擎, 核心玩法架构, UI/UX | [TapTap](https://www.taptap.cn) |
| **Forever Tomato · 别挡我吃番茄！** `2026.11` | **GitHub Game Off 2026（主题 "Shift"）** — 基于 Godot 4.4.1 开发的 2D 解谜冒险游戏，设计双模式机械臂切换机关与确定性状态机，附完整中英双语开发与操作文档。 | Godot 4.4.1, GDScript | [仓库地址](https://github.com/MartianJ666/ForeverTomato) |

## 🏗️ 工程关注点与技术方法论

* **身份安全与状态一致性工程**：在 `AegisPassport` 中拒绝“能登录就行”的粗糙实现，从传输层 RSA 加密、OAuth2 授权同意页防 CSRF 校验、到密码修改后基于 `credentials_version` 的全端 Token 吊销，围绕真实安全边界编写 16 组后端测试与 5 组前端测试进行回归验证。
* **确定性 AI Agent 流水线设计**：在企业 OA 项目中将“非结构化理解”与“确定性权限约束”解耦，通过结构化 `Skill` 契约约束模型输入输出，保证权限策略可审计、可回溯。
* **硬件约束下的底层排障能力**：熟悉从 Linux 内核源码裁剪、驱动移植到用户态渲染管线兼容的完整排障链路，习惯在算力与资料受限条件下通过实验定位根因。
* **极限周期下的产品闭环交付**：作为 **焜星 Quastars** 负责人，多次在 21–30 天窗口期内完成从创意立项、模块拆解、跨职能协作到成品上架的全流程交付。

## 🤔 自我评价

我更喜欢构建完整、可验证的系统，而不是停留在教程级别的孤立 Demo。

作为**英语语言智能实验班（外国语学院与计算机学院交叉培养）**的学生，我习惯直接从具体工程约束出发解决问题：**如何在不可信网络下建立标准化的单点登录与权限边界？如何让 AI Agent 在解析复杂应用包体时保持确定性与权限可控？如何让老旧移动芯片跨越内核代际运行现代系统与 3D 负载？**

这些问题驱动我持续跨越全栈边界——从在 Spring Boot 中打磨 13 个版本的 Flyway 数据库迁移与 OAuth2 状态机，到用 Python 编排确定性 Agent 流水线、在嵌入式硬件上移植 Linux 5.15 内核，再到带领团队在限时 Game Jam 中按期交付可玩作品。

我相信可靠的软件工程源于**清晰的责任边界、对已知限制的诚实记录，以及公开发布前的扎实迭代**。

如果你也对**后端安全架构、AI Agent 工程化、嵌入式 Linux 或独立游戏开发**感兴趣，欢迎通过 [quastars.com](https://www.quastars.com) 或仓库 Issue 与我交流！

联系我：  
QQ：3459956697  
邮箱：3459956697@qq.com/martianj@quastars.com  
[微信二维码](https://github.com/MartianJ666/MartianJ/blob/main/WeChat.jpg)
[B站](https://space.bilibili.com/405738368)  

</details>

# Hi, I'm MartianJ 👋

**English (Language Intelligence Experimental Class)** @ Guilin University of Technology (2026–2030) · Founder & Lead @ [**焜星 Quastars**](https://quastars.com)

Full-stack & systems builder across **IAM / Security**, **OpenWrt & Linux Kernel**, **AI Agents**, **Android Interconnectivity**, and **Indie Games**.  
热衷于构建完整、可复现的端到端系统，涵盖**身份安全架构**、**OpenWrt 与嵌入式内核**、**确定性 AI Agent**、**跨设备互联**与**独立游戏开发**。

---

## 🛠 Tech Stack · 技术栈

| Area · 领域 | Stack · 技术标签 |
| :--- | :--- |
| **Backend & Security** | `Java` `Spring Boot` `Spring Security` `OAuth2 / OIDC` `Python` `Flyway` `SQL` `Docker` `Nginx` |
| **Systems & Networking** | `C / C++` `Linux Kernel` `OpenWrt` `nftables` `ucode` `LuCI` `Device Tree` `Vulkan / GPU` |
| **App, AI & Typography** | `Android` `Kotlin` `LLM Tool Calling / Agent` `RBAC / ABAC` `Skia PathOps` `OpenType` |
| **Frontend & Game Dev** | `TypeScript` `JavaScript` `Vue 3` `Vuetify` `Vite` `Godot 4` `GDScript` |

---

## 🧩 Featured Projects · 代表项目

| Project · 项目 | Highlights · 核心亮点 | Stack | Links |
| :--- | :--- | :--- | :--- |
| **AegisPassport** `2026.6–11` | Enterprise IAM & OAuth 2.1 / OIDC SSO server with RSA login encryption, 4-tier RBAC, `credentials_version` global revocation, `@Audit` aspect, Flyway `V1–V13`, and 21 test suites.<br>独立全栈开发的企业级统一身份认证与单点登录中心。 | `Java` `Spring Boot` `Vue 3` `Docker` | [BackEnd](https://github.com/MartianJ666/AegisPassport-BackEnd) · [FrontEnd](https://github.com/MartianJ666/AegisPassport-FrontEnd) |
| **OpenWrt Dual-WAN & Uplink Suite** `2026.12` | End-to-end portable router network stack: kernel `nftables` proxy leak-guard, atomic Mihomo sync, captive portal relay, WISP failover, diagnostics, LuCI & portrait touchscreen console.<br>OpenWrt 便携路由双 WAN 防泄漏、代理同步、Portal 中继与竖屏触控全栈套件。 | `Python` `nftables` `ucode` `LuCI` `JS` | [leak-guard](https://github.com/MartianJ666/openwrt-proxy-leak-guard) · [sub-sync](https://github.com/MartianJ666/openwrt-mihomo-sub-sync) · [portal-relay](https://github.com/MartianJ666/openwrt-portal-relay) · [wisp-uplink](https://github.com/MartianJ666/openwrt-wisp-uplink) · [uplink-guard](https://github.com/MartianJ666/openwrt-uplink-guard) · [diagnostics](https://github.com/MartianJ666/openwrt-link-diagnostics) · [console](https://github.com/MartianJ666/openwrt-uplink-console) · [e5-app](https://github.com/MartianJ666/e5-infoscreen-uplink-app) |
| **HyperConnectivity** `2026.12` | Xiaomi Interconnectivity (MiShare & Smart Desktop) for any Android tablet — file transfer, remote phone control, and resizable floating phone app windows.<br>面向不限型号平板的小米互传与妙享桌面，支持独立悬浮窗操控手机应用。 | `Java` `Android` | [Repo](https://github.com/MartianJ666/HyperConnectivity) |
| **Aechol Sans（洄声黑体 / 展示体）** `2026.12` | Free open-source commercial bilingual typeface family (OFL 1.1) covering all 8,105 GB standard Simplified Chinese glyphs, built with Python & Skia PathOps.<br>免费开源可商用中英文字体家族，完整覆盖 8,105 个通用规范简体汉字。 | `Python` `Skia PathOps` `OpenType` | [Repo](https://github.com/MartianJ666/AecholSans) |
| **Embedded Linux & Bring-up** `2026.7–12` | Ported Linux 5.15 & HyperOS 3 onto Unisoc UD710 (4.14 → 5.15, PowerVR GPU); OpenWrt 6.18 SC2355 Wi-Fi & SC27xx USB-PD fixes and AVB unlock for ZTE Yuanhang 41S.<br>展讯 UD710 内核跨代移植与中兴远航 41S OpenWrt 6.18 驱动修复及手动解 AVB。 | `C` `Linux Kernel` `OpenWrt` | [kernel-fixes](https://github.com/MartianJ666/kernel-fixes-for-ZTEyh41s) · [dis_avb](https://github.com/MartianJ666/dis_avb-for-ZTE-Voyage-41-s) |
| **Multi-Platform App Conversion OA** `2026.10–Now` | Deterministic 3-stage `Agent + Skill` pipeline converting `APK / IPA / EXE` into lightweight mini-apps with automated RBAC/ABAC policy mapping.<br>大创核心项目：三阶段确定性 Agent 流水线实现异构客户端轻量化转换。 | `Python` `LLM Agent` `RBAC / ABAC` | Private (Open-sourcing soon) |
| **Indie Games & Web Tools** `2026.10–12` | **《失谐周期》** (TapTap Spotlight 21-Day Jam) & **Forever Tomato** (GitHub Game Off 2026) built in Godot 4; **RandomName** Bilibili username generator trained on 100k+ real handles.<br>Godot 4 独立游戏作品与基于 B 站 10W+ 真实用户名的取名工具。 | `Godot 4` `GDScript` `JS` | [LoseToLoop](https://github.com/MartianJ666/LoseToLoop) · [ForeverTomato](https://github.com/MartianJ666/ForeverTomato) · [RandomName](https://github.com/MartianJ666/RandomName) ([Live](https://biliqm.quastars.top)) |

---

## 🤝 Open Source Contributions · 开源贡献

* **[openfilm/openfilm](https://github.com/openfilm/openfilm)** (`5 Merged PRs`) — Windows CUDA preference, zero-copy `scale_cuda` pipeline & NVENC session guard ([#643](https://github.com/openfilm/openfilm/pull/643)); parallel multi-timeline NLE export probing ([#642](https://github.com/openfilm/openfilm/pull/642)); smallest-first `soundAhead` scheduling ([#641](https://github.com/openfilm/openfilm/pull/641)); streaming `ffprobe` keyframe parsing ([#640](https://github.com/openfilm/openfilm/pull/640)); Win32 process-tree cancellation & locked rename retries ([#637](https://github.com/openfilm/openfilm/pull/637)).
* **[tiann/iDroid](https://github.com/tiann/iDroid)** (`1 Open PR`) — Added Huawei Maleoon 910 (Vulkan 1.2) GPU adaptation support ([#5021](https://github.com/tiann/iDroid/pull/5021)).

---

## 📫 Contact · 联系我

`QQ: 3459956697` · `Email: martianj@quastars.com / 3459956697@qq.com` · [Website](https://quastars.com) · [Bilibili](https://space.bilibili.com/405738368) · [WeChat QR](https://github.com/MartianJ666/MartianJ666/blob/main/WeChat.jpg)

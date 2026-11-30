<div align="center">

# 🧭 v2rayNG 路由规则转换器

**专为 [`2dust/v2rayNG`](https://github.com/2dust/v2rayNG) 打造的纯前端单文件路由规则格式化、多套合并与二维码导入工具**

[![Single File HTML](https://img.shields.io/badge/Single--File-HTML-blue?style=flat-square&logo=html5)](./v2rayng-routing-converter.html)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-brightgreen?style=flat-square)](#)
[![Local Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20Offline-success?style=flat-square)](#-隐私与安全)
[![v2rayNG Compatible](https://img.shields.io/badge/v2rayNG-1.x%20%2F%202.x-orange?style=flat-square)](https://github.com/2dust/v2rayNG)
[![QR Code](https://img.shields.io/badge/QR%20Code-Version%201--40%20UTF--8-purple?style=flat-square)](#-核心功能)

[在线使用](#-快速开始) · [为什么需要它](#-为什么需要它) · [核心功能](#-核心功能) · [v2rayNG 导入步骤](#-v2rayng-导入步骤) · [部署到 GitHub Pages](#-部署到-github-pages)

</div>

---

## ✨ 简介

配置 **v2rayNG** 自定义路由时，直接导入手写 JSON 或第三方规则经常遇到 **导入报错、列表闪退、IP 与域名混写失效、旧规则被覆盖、多套规则互相打架** 等问题。

本项目提供一个 **零外部依赖、单文件离线可运行** 的网页工具：所有解析、多套合并、冲突检测与二维码生成均在你的浏览器本地完成，不上传任何规则数据。

---

## 🚀 快速开始

### 方式一：在线访问（GitHub Pages）

> 将本仓库开启 GitHub Pages 后即可直接访问：
>
> **`https://<你的用户名>.github.io/<仓库名>/`**

### 方式二：本地离线使用

直接下载 [v2rayng-routing-converter.html](./v2rayng-routing-converter.html)，用任意现代浏览器双击打开即可使用，完全无需联网。

---

## 🔍 为什么需要它？

基于 `2dust/v2rayNG` 源码（`RulesetItem.kt`、`SettingsManager.kt`、`RoutingSettingsViewModel.kt`、`CoreConfigManager.kt`）核实，直接导入规则最容易踩以下 **5 个坑**：

| 常见问题 | 底层原因 | 本工具如何解决 |
| :--- | :--- | :--- |
| **1. IP 和域名写在同一条里失效** | Xray 单条规则内部是 **`AND`（且）** 关系，同一规则同时含 `ip` 与 `domain` 几乎永不匹配 | 默认开启 **自动拆分 IP 与域名**，拆为两条独立规则变为 `OR`（或）关系 |
| **2. 导入后报错或闪退（2.0~2.4.1）** | 部分 `v2rayNG 2.x` 版本要求每条规则带有唯一 `id`，缺失或重复可能引发列表异常 | 默认生成唯一 **UUID v4 (`id`)** 并显式输出 `enabled` / `locked` 布尔字段 |
| **3. 导入后原来的大陆直连规则全没了** | 剪贴板/二维码导入会清空所有未锁定（`locked != true`）的旧规则 | 内置 `2dust/v2rayNG` 官方 **White / Black / Global** 预设一键追加合并 |
| **4. `domain` 里误写了纯 IP** | 形如 `domain:203.0.113.10` 的规则在 Xray 中无法匹配纯 IP 直连请求 | 自动识别并把误写在 `domain` 中的纯 IPv4/CIDR 移入 `ip` 列表 |
| **5. 多套规则前后顺序导致被提前拦截** | v2rayNG 按从上到下首条命中即停，`direct` 在上可能会截走下面 `proxy` 的子域名 | 实时检测跨出站 **IP/子域名遮挡冲突**，支持一键 **`阻断 → 代理 → 直连`** 智能排序 |

---

## 🛠️ 核心功能

- **简约扁平化分栏工作台**：采用零阴影、1px 细边框与纯 SVG 线框图标设计，桌面端左右分栏视口对齐且独立滚动；低频配置收进顶部 **「高级选项」** 弹出面板，说明收进 **「使用指南」** 弹窗（支持 `Esc` 关闭）。
- **多格式自动识别**：支持 `v2rayNG` 规则数组、单条 JSON 规则、多段拼接 JSON（直接粘贴多个 `[...]`）、Xray 完整 `config.json`（自动提取 `routing.rules`）、Clash 规则与纯文本域名/IP 列表。
- **多套规则管理与合并**：
  - 默认以 1 个空白规则输入套启动，支持 **添加一套**、批量导入/拖放多个 `.json` / `.txt` 文件、单套启停、自定义名称、**单套折叠/展开** 与上下调整优先级。
  - 每套卡片固定高度（`168px`）并自带内部滚动条，添加再多套也不会挤压变形。
  - 自动识别同一框内的多段 JSON，支持 **`拆为多套`** 一键拆分独立调序。
  - 顶部快捷分段开关支持 **`按顺序拼接`** / **`同出站合并去重`** 与 **`按输入顺序`** / **`阻断 → 代理 → 直连`**。
- **导入流程 6 项自检 & 告警一键修复**：
  - 顶部状态胶囊实时显示 6 项自检状态（点开看明细），包括非空、JSON 数组/URL 格式、`RulesetItem` 类型、唯一 UUID、Xray 语义与二维码容量。
  - 检测到跨出站遮挡或 IP/域名未拆分时，告警条直接提供 **`立即智能排序`** / **`立即开启拆分`** 一键修复按钮。
- **离线二维码导入（Version 1–40 / UTF-8）**：
  - 内置纯前端二维码编码器，自动压缩为紧凑单行 UTF-8 JSON，无需跨设备复制粘贴长文本。
  - 支持 **放大全屏扫码** 与 **下载二维码 PNG**（当规则较多二维码较密时，保存 PNG 到手机在 v2rayNG 扫码页右上角选相册图片即可识别）。
  - 支持输入规则订阅 URL 生成二维码（适配 `v2rayNG 2.4.2+`）；超出 2,953 字节上限时支持 **`省略 id 重试`**。
- **规则预览筛选搜索 & 亮暗主题**：预览卡片支持按 `全部 / proxy / direct / block` 筛选与关键词搜索；右上角支持亮色/暗色主题切换，`复制 JSON` 支持 `Ctrl+Shift+C` 快捷键与已复制状态反馈。

---

## 📱 v2rayNG 导入步骤

> ⚠️ **注意区分入口**：首页右上角 `+` → `从剪贴板导入` 仅用于导入代理节点链接；**路由规则必须从「路由设置」内导入！**

1. 打开手机端 **v2rayNG** → 点击左上角菜单 ≡ → 进入 **`路由设置`**。
2. 点击右上角 **`⋮`** 菜单，按你的方式选择：
   - **剪贴板导入**：在网页端点击右上角 **`复制 JSON`**（或按 `Ctrl+Shift+C`） → 在 v2rayNG 选择 **`从剪贴板导入规则集`**。
   - **二维码导入**：在网页端切换到 **`二维码导入`** 标签页 → 在 v2rayNG 选择 **`从二维码导入规则集`**，直接扫屏幕或点击右上角相册图标选择下载的 `v2rayng-routing-qr.png`。

---

## 📋 支持的 `RulesetItem` 字段速查

| 字段 | 类型 | 说明 | 示例 |
| :--- | :--- | :--- | :--- |
| `id` | `string` | 唯一 UUID（建议保留以兼容 `v2rayNG 2.x`） | `"550e8400-e29b-41d4-a716-446655440000"` |
| `remarks` | `string` | 规则备注名 | `"代理 - 域名"` |
| `outboundTag` | `string` | 出站标签（`proxy` / `direct` / `block` 或自定义节点名） | `"proxy"` |
| `ip` | `string[]` | IP / CIDR / `geoip:` 列表 | `["geoip:private", "1.1.1.1"]` |
| `domain` | `string[]` | `domain:` / `full:` / `keyword:` / `regexp:` / `geosite:` | `["domain:example.com", "geosite:google"]` |
| `port` | `string` | 端口或端口范围（必须为字符串） | `"443"`、`"0-65535"` |
| `network` | `string` | 传输协议（`tcp`、`udp` 或 `tcp,udp`） | `"udp"` |
| `protocol` | `string[]` | 嗅探到的应用层协议 | `["bittorrent"]` |
| `process` | `string[]` | Android 包名列表（需开启 TUN + `routeOnly`） | `["com.example.app"]` |
| `enabled` | `boolean` | 是否启用该规则 | `true` |
| `locked` | `boolean` | 是否锁定（开启后下次导入或切换预设时不删除） | `false` |

---

## 🌐 部署到 GitHub Pages

1. 将 [v2rayng-routing-converter.html](./v2rayng-routing-converter.html) 复制或重命名为 **`index.html`**。
2. 创建一个公开的 GitHub 仓库并将 `index.html` 上传到仓库根目录（`main` 分支）。
3. 进入仓库 **`Settings`** → **`Pages`**，在 **Branch** 中选择 **`main`** 与 **`/ (root)`**，点击 **`Save`**。
4. 等待 1~2 分钟，页面顶部出现 `https://<你的用户名>.github.io/<仓库名>/` 即可访问。

---

## 🔒 隐私与安全

- **100% 本地运行**：无后端、无数据库、无任何第三方 CDN 或统计脚本。
- **数据零上传**：你粘贴的代理/直连域名、IP 与规则仅在当前浏览器内存中处理。

## 🙏 致谢

- 规则结构、预设模板与导入行为分析基于开源项目 [**2dust/v2rayNG**](https://github.com/2dust/v2rayNG)。

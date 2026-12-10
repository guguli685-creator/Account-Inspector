# Account Inspector

> 查你的 Google 账号是哪天注册的、用了几年、在哪注册的。
>
> 
> Find when your Google account was created, how long you've had it, and where it was registered.

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://guguli685-creator.github.io/Account-Inspector/)
[![HTML](https://img.shields.io/badge/HTML-Single%20Page-orange)](./index.html)

**在线体验 Live Demo:** https://guguli685-creator.github.io/Account-Inspector/

**语言 Language:** [中文](#-中文) · [English](#-english)

---

## 🇨🇳 中文

### 这是什么？

一个纯前端、单页面的 Google 账号检查工具。不用装应用、不用注册账号，打开 `index.html` 就能用。

导入 Google Takeout 导出的压缩包，即可查看账号注册时间、使用年限、注册国家/地区及初始注册 IP，还能导出 HTML、PDF 或 JSON 报告。

### ✨ 功能清单

| 功能 | 说明 |
|---|---|
| 📅 注册时间 | 账号创建时间（含原始值），精确到秒 |
| ⏳ 使用年限 | 年 / 月 / 天、累计天数、下次周年倒计时 |
| 🌍 注册国家/地区 | 初始注册国家/地区（含国旗） |
| 🌐 初始注册 IP | 账号创建时的 IP 地址 |
| 📧 绑定信息 | 绑定邮箱、绑定手机（如 Takeout 文件中包含） |
| 📤 导出报告 | 一键导出 HTML / PDF（打印）/ JSON / 复制文本 |
| 🌐 三种语言 | 中文 / English / 日本語，界面内即时切换 |
| 🎨 外观主题 | 浅色 / 深色 / 跟随系统 |

### 🖥️ 怎么用

1. 打开 [Google Takeout](https://takeout.google.com/settings/takeout/custom/google_account)，导出「Google 账号」数据，下载 ZIP
2. 打开 https://guguli685-creator.github.io/Account-Inspector/ ，或本地双击打开 `index.html`
3. 把 ZIP 拖进来（或选择解压后的 HTML），查看报告，一键导出

### 🔒 安全与隐私

- **所有解析都在当前浏览器本地内存中完成。** 文件不上传、不联网、不经过任何服务器。
- 不存密码、不存 Token、不读 Cookie。
- 导出的报告是你自己的文件，保存在本地。

### 📁 文件结构

```text
.
├── index.html          # 主页面（单文件，全部功能都在里面）
├── README.md
└── LICENSE
```

---

## 🇬🇧 English

### What is this?

A pure front-end, single-page Google account inspector. No install, no sign-up — just open `index.html`.

Import your Google Takeout export and see your account's creation date, age, registration country/region, and signup IP — then export the report as HTML, PDF, or JSON.

### ✨ Features

| Feature | Description |
|---|---|
| 📅 Creation date | Account creation time (with raw value), precise to the second |
| ⏳ Account age | Years / months / days, total days, next anniversary countdown |
| 🌍 Country / Region | Initial registration country/region (with flag) |
| 🌐 Signup IP | IP address used when the account was created |
| 📧 Linked info | Recovery email, phone (if included in the Takeout file) |
| 📤 Export report | Export as HTML / PDF (print) / JSON / copy text in one click |
| 🌐 3 languages | 中文 / English / 日本語, switch instantly in the app |
| 🎨 Themes | Light / Dark / Follow system |

### 🖥️ How to use

1. Export your Google Account data from [Google Takeout](https://takeout.google.com/settings/takeout/custom/google_account) and download the ZIP
2. Open https://guguli685-creator.github.io/Account-Inspector/ , or double-click `index.html` locally
3. Drop the ZIP in (or pick the extracted HTML), view the report, export it in one click

### 🔒 Security & privacy

- **All parsing happens locally in your browser's memory.** Nothing is uploaded, no network requests, no servers involved.
- No passwords, no tokens, no cookies are stored or read.
- The report you export is your own file, saved locally.

### 📁 File structure

```text
.
├── index.html          # Main page (single file, everything inside)
├── README.md
└── LICENSE
```

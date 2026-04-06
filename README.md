# AI Response Manager / AI Conversation Curator (ACC) 🤖

[![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-4285F4?style=flat-square&logo=google-chrome&logoColor=white)](#)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-brightgreen?style=flat-square)](#)
[![Vanilla JS](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](#)
[![IndexedDB](https://img.shields.io/badge/Database-IndexedDB-blue?style=flat-square)](#)

[English](#english) | [Simplified Chinese](#simplified-chinese)

---

<h2 id="english">English</h2>

### 1. Abstract
The **AI Conversation Curator (ACC)** is a browser extension that solves the challenge of managing lengthy and difficult-to-retrieve AI conversation histories. It enables users to selectively save answer fragments from various AI dialogue platforms (e.g., ChatGPT, DeepSeek, Kimi, AI Studio) and provides features for intelligent retrieval and management through a local database.

This extension was developed as a project for the <CS250 Software Engineering> course at the **Macau University of Science and Technology (MUST)**.

### 2. Core Functions
*   **Selective Saving:**
    *   Save an entire AI response, with Markdown formatting retained, using the 'Save to ACC' button injected below each answer.
    *   Save a specific portion of text using the floating 'Save Selected' button that appears upon text selection.
*   **Local Data Persistence:** All data is stored locally in IndexedDB, ensuring user privacy and security with no cloud dependencies.
*   **Intelligent Source Tracing:** A 'Source' button on each saved entry provides a one-click link back to the original conversation. The feature automatically scrolls to the text's original position and applies a temporary highlight.
*   **Dashboard Management:**
    *   A comprehensive dashboard for viewing all saved entries.
    *   Supports full-text and keyword search.
    *   Allows users to expand content, edit titles, and delete entries.
    *   Includes functionality for batch selection and deletion of multiple entries.
*   **User and UI Settings:**
    *   A complete user authentication system with registration, login, and a screen lock feature.
    *   Account management features, including account switching and deletion.
    *   UI customization options, such as theme (Light/Dark mode) and font size adjustment.
    *   A built-in utility for network speed measurement.

### 3. Technical Architecture
| Component | Technology |
| :--- | :--- |
| **Framework** | Manifest V3 Browser Extension Standard |
| **Language** | JavaScript ES6+ (Lightweight, native JS with no heavy dependencies) |
| **Database** | IndexedDB with a Promise-based wrapper for asynchronous transactions. |
| **Background Script** | Service Worker architecture for data transactions and message routing. |
| **Content Script** | DOM listeners and `MutationObserver` for injecting UI elements into dynamic Single-Page Applications (SPAs). |

### 4. Installation
1. Clone or download this repository.
2. Open the Chrome browser and navigate to `chrome://extensions/`.
3. Enable "Developer mode" in the top-right corner.
4. Click "Load unpacked" and select the project's root directory (the one containing `manifest.json`).
5. Pin the extension to the toolbar for easy access.

### 5. Display of Plugin Usage

<br>

**Figure 1: Registration and Login**
*   The system provides a user interface for account registration and login. Password policies require at least 8 characters, including one uppercase letter.

![Figure 1: Registration and Login Interface](docs/images/login_register.jpg)
*(Please upload the screenshot here and name it `login_register.jpg`)*

<br>

**Figure 2: Text Selection and Saving**
*   Users can save content either by clicking the button injected into the AI response or by using the floating button after selecting text.

![Figure 2: Saving Features](docs/images/saving_text.jpg)
*(Please upload the screenshot here and name it `saving_text.jpg`)*

<br>

**Figure 3: Dashboard for Content Management**
*   The dashboard displays all saved entries. Users can edit titles, search for content, and perform batch deletion operations.

![Figure 3: Dashboard and Batch Operations](docs/images/dashboard_management.jpg)
*(Please upload the screenshot here and name it `dashboard_management.jpg`)*

<br>

**Figure 4: Source Redirection and Highlighting**
*   Clicking the 'Source' button redirects the user to the original webpage, scrolls to the saved content, and applies a visual highlight.

![Figure 4: Source Tracing and Highlighting](docs/images/source_tracing.jpg)
*(Please upload the screenshot here and name it `source_tracing.jpg`)*

<br>

**Figure 5: UI Customization**
*   The settings panel allows users to switch between light and dark themes, adjust the global font size, and measure network speed.

![Figure 5: Theme and Font Settings](docs/images/settings_theme.jpg)
*(Please upload the screenshot here and name it `settings_theme.jpg`)*

<br>

**Figure 6: Lock Screen and Account Management**
*   The application includes a lock screen for privacy and allows users to switch between different accounts.

![Figure 6: Lock Screen Interface](docs/images/lock_screen.jpg)
*(Please upload the screenshot here and name it `lock_screen.jpg`)*


### 📄 License
This project is for educational purposes. (MIT License / MUST Courseware)

---

<h2 id="simplified-chinese">简体中文</h2>

### 1. 项目简介
**AI Conversation Curator (ACC)** 是一款浏览器扩展程序，旨在解决 AI 对话历史冗长、难以检索的痛点。该系统允许用户从 ChatGPT、DeepSeek、Kimi、AI Studio 等 AI 对话平台中，选择性地保存回答片段，并通过本地数据库进行智能检索和管理。

本项目为**澳门科技大学 (MUST)** 《CS250 软件工程》课程开发项目。

### 2. 核心功能
*   **选择性保存：**
    *   通过注入在每个回答下方的“保存到ACC”按钮，保存完整的AI回复（保留Markdown格式）。
    *   选中文本后，使用出现的“保存所选”悬浮按钮，精准保存特定片段。
*   **本地数据持久化：** 所有数据均存储于本地 IndexedDB，确保用户隐私安全，无任何云端依赖。
*   **智能溯源定位：** 每个卡片上的“来源”按钮可一键跳回原始对话。该功能会自动滚动到文本的初始位置并施加临时高亮。
*   **仪表盘管理：**
    *   一个用于查看所有已存条目的综合性仪表盘。
    *   支持全文搜索和关键词检索。
    *   允许用户展开内容、编辑标题和删除条目。
    *   包含批量选择和删除多项条目的功能。
*   **用户及界面设置：**
    *   完整的用户认证系统，包含注册、登录和屏幕锁定功能。
    *   账号管理功能，包括账户切换和注销。
    *   界面自定义选项，如主题（明亮/暗黑模式）和字体大小调整。
    *   一个用于网络速度测量的内置工具。

### 3. 技术架构
| 模块 | 技术方案 |
| :--- | :--- |
| **框架** | Manifest V3 浏览器扩展标准 |
| **语言** | JavaScript ES6+ (轻量级，原生JS，无重度框架依赖) |
| **数据库** | IndexedDB，并使用基于Promise的封装器处理异步事务。 |
| **后台脚本** | Service Worker 架构，用于数据处理和消息路由。 |
| **内容脚本** | DOM监听器和 `MutationObserver`，用于在动态单页应用(SPA)中注入UI元素。 |

### 4. 安装指南
1. 克隆或下载此代码仓库。
2. 打开 Chrome 浏览器并访问 `chrome://extensions/`。
3. 在页面右上角启用“开发者模式”。
4. 点击“加载已解压的扩展程序”，并选择本项目的根目录（包含 `manifest.json` 的文件夹）。
5. 将扩展程序固定到工具栏以便访问。

### 5. 插件使用展示

<br>

**图 1: 注册与登录**
*   系统提供了用户账户注册和登录界面。密码策略要求至少8个字符，并包含一个大写字母。

![图 1: 注册与登录界面](docs/images/login_register.jpg)
*(请在此处上传截图，并命名为 `login_register.jpg`)*

<br>

**图 2: 文本选择与保存**
*   用户可通过点击注入在AI回复中的按钮来保存内容，或在选择文本后使用悬浮按钮进行保存。

![图 2: 保存功能](docs/images/saving_text.jpg)
*(请在此处上传截图，并命名为 `saving_text.jpg`)*

<br>

**图 3: 用于内容管理的仪表盘**
*   仪表盘展示所有已存条目。用户可以编辑标题、搜索内容，并执行批量删除操作。

![图 3: 仪表盘与批量操作](docs/images/dashboard_management.jpg)
*(请在此处上传截图，并命名为 `dashboard_management.jpg`)*

<br>

**图 4: 来源重定向与高亮**
*   点击“来源”按钮会将用户重定向至原始网页，滚动到已存内容的位置，并应用视觉高亮效果。

![图 4: 溯源与高亮](docs/images/source_tracing.jpg)
*(请在此处上传截图，并命名为 `source_tracing.jpg`)*

<br>

**图 5: 界面自定义**
*   设置面板允许用户在明亮和暗黑主题间切换，调整全局字体大小，并测量网络速度。

![图 5: 主题与字体设置](docs/images/settings_theme.jpg)
*(请在此处上传截图，并命名为 `settings_theme.jpg`)*

<br>

**图 6: 锁屏与账户管理**
*   应用包含一个用于保护隐私的锁屏界面，并允许用户在不同账户间切换。

![图 6: 锁屏界面](docs/images/lock_screen.jpg)
*(请在此处上传截图，并命名为 `lock_screen.jpg`)*


### 📄 License
This project is for educational purposes. (MIT License / MUST Courseware)

# Projects
Course Projects

# AI Conversation Curator (ACC) / AI Response Manager 🤖

[![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-4285F4?style=flat-square&logo=google-chrome&logoColor=white)](#)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-brightgreen?style=flat-square)](#)
[![Vanilla JS](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](#)
[![IndexedDB](https://img.shields.io/badge/Database-IndexedDB-blue?style=flat-square)](#)

[English](#english) | [Simplified Chinese](#simplified-chinese)

---

<h2 id="english">🇺🇸 English</h2>

### 📖 Abstract
The **AI Conversation Curator (ACC)** (Project Name: AI Response Manager) is a browser extension designed to address the pain points of lengthy and difficult-to-retrieve AI conversation histories. The system allows users to selectively save answer fragments from AI dialogue platforms (such as ChatGPT, DeepSeek, Kimi, Google AI Studio, etc.) and intelligently retrieve and manage them through a local database.

Developed as a project for the course 《Software Engineering》 at the **Macau University of Science and Technology (MUST)**.

### ✨ Core Features
*   **Selective Saving:** Two saving modes available:
    1.  **In-Bubble Saving:** Click the custom button injected directly into the AI's answer bubble to save the entire response (retaining Markdown formatting).
    2.  **Selection Saving:** A floating widget appears when you highlight specific text, perfect for saving exact snippets.
*   **Privacy-First Local Storage:** Zero cloud dependencies. All data is securely persisted locally using `IndexedDB`.
*   **Intelligent Source Tracing:** One-click "Source" button to jump back to the exact conversation. Uses a smart fallback positioning strategy (Official ID -> DOM Index -> DNA Text Matching) with highlight animations.
*   **Powerful Dashboard:** 
    *   Full-text and keyword search.
    *   Grid view with collapsible long-text previews.
    *   Bulk selection and one-click deletion.
    *   Customizable entry titles.
*   **User & Settings System:**
    *   Mock Login/Signup system with lock-screen functionality.
    *   Profile management (Avatar, Name, Gender).
    *   UI Customization: Dark/Light mode toggle, global font-size adjustment slider.
    *   Built-in network latency tester.

### 🛠 Tech Stack
| Component | Technology / Method |
| :--- | :--- |
| **Core Framework** | Manifest V3 Browser Extension Standard |
| **Language** | Vanilla JavaScript (ES6+), HTML5, CSS3 (No heavy framework dependencies) |
| **Database** | IndexedDB (Encapsulated with Promise-based native API) |
| **Background** | Service Worker (`background.js`) for transaction and message routing |
| **DOM Manipulation** | `MutationObserver` for dynamic SPA page injection (`content-script.js`) |

### 🚀 Installation
1. Clone or download this repository to your local machine.
2. Open Google Chrome (or Edge) and navigate to `chrome://extensions/`.
3. Enable **"Developer mode"** in the top right corner.
4. Click **"Load unpacked"** and select the folder containing this project (the folder with the `manifest.json` file).
5. Pin the extension to your browser toolbar for easy access.

### 📸 Usage & Screenshots

#### 1. Registration & Login
Password requirements: At least 8 characters and one uppercase letter.

![Register and Login](docs/images/login_register.jpg)
*(Note for uploader: Please place the screenshot of the login/registration page here and ensure it is named `login_register.jpg`)*

#### 2. Select Text and Saving
Use the injected save button in the chat or the floating widget for highlighted text.

![Save Features](docs/images/saving_text.jpg)
*(Note for uploader: Please place the screenshot of the save button and floating widget here and ensure it is named `saving_text.jpg`)*

#### 3. Dashboard Management & Batch Delete
View all saved cards, edit titles, select multiple entries for batch deletion, or clear all.

![Dashboard Management](docs/images/dashboard_management.jpg)
*(Note for uploader: Please place the screenshot of the dashboard grid and batch select feature here and ensure it is named `dashboard_management.jpg`)*

#### 4. Smart Tracing (Source Redirection)
Clicking the "Source" button automatically opens the original URL, scrolls to the exact location of the saved text, and highlights it.

![Smart Tracing](docs/images/source_tracing.jpg)
*(Note for uploader: Please place the screenshot showing the text highlight jump effect here and ensure it is named `source_tracing.jpg`)*

#### 5. Settings, Font & Theme Switching
Switch between Light/Dark mode, adjust the reading font size, and test network speed.

![Settings and Theme](docs/images/settings_theme.jpg)
*(Note for uploader: Please place the screenshot of the settings page and dark mode here and ensure it is named `settings_theme.jpg`)*

#### 6. Lock Screen & Account Switching
Lock your dashboard for privacy or switch between mock accounts.

![Lock Screen](docs/images/lock_screen.jpg)
*(Note for uploader: Please place the screenshot of the lock screen UI here and ensure it is named `lock_screen.jpg`)*

### 👨‍💻 Team
**Macau University of Science and Technology (MUST)**
*   Liu Yukun
*   Tao Weihao
*   Wu Jiawei
*   Wang Wenxuan
*   Deng Shen

### 📄 License
This project is for educational purposes. (MIT License / MUST Courseware)

---

<h2 id="simplified-chinese">🇨🇳 简体中文</h2>

### 📖 项目简介
**AI Conversation Curator (ACC)**（项目名称：AI Response Manager）是一款浏览器扩展程序，旨在解决 AI 对话历史冗长、难以检索的痛点。该系统允许用户从 ChatGPT、DeepSeek、Kimi、Google AI Studio 等 AI 对话平台中，选择性地保存回答片段，并通过本地数据库进行智能检索和管理。

本项目为**澳门科技大学 (MUST)** 《软件工程》课程开发项目。

### ✨ 核心功能
*   **选择性保存：** 提供两种保存模式：
    1.  **气泡内保存：** 点击注入在 AI 回复气泡底部的自定义按钮，保存完整回答（保留 Markdown 格式）。
    2.  **划词保存：** 选中文本后右下角出现悬浮球，精准保存所需的特定片段。
*   **本地存储，隐私优先：** 零云端依赖。所有数据均通过 `IndexedDB` 安全地持久化存储在本地。
*   **智能溯源定位：** 一键点击“来源(Source)”即可跳回原始对话。采用多级降级定位策略（官方ID -> DOM节点索引 -> DNA文字哈希匹配），并伴有高亮闪烁效果。
*   **强大的仪表盘管理：**
    *   支持全文与关键词模糊搜索。
    *   卡片式网格布局，支持长文本的展开/收起预览。
    *   支持批量勾选删除、一键清空。
    *   支持自定义修改保存记录的标题。
*   **用户与设置系统：**
    *   模拟注册/登录系统，支持仪表盘锁屏功能。
    *   个人资料管理（修改头像、昵称、性别）。
    *   个性化 UI：深色/浅色模式切换，全局字号滑动无极调节。
    *   内置网络延迟测速小工具。

### 🛠 技术栈
| 模块 | 技术与实现方案 |
| :--- | :--- |
| **核心框架** | Manifest V3 浏览器扩展标准 |
| **开发语言** | 原生 JavaScript (ES6+), HTML5, CSS3 (轻量化，无重度框架依赖) |
| **本地数据库** | IndexedDB (通过 Promise 异步 API 封装) |
| **后台运行** | Service Worker (`background.js`) 负责数据事务与跨域消息路由 |
| **DOM 交互** | 利用 `MutationObserver` 监听动态 SPA 页面 (`content-script.js`) 解决重复注入问题 |

### 🚀 安装指南
1. 将本项目克隆或下载到本地解压。
2. 打开 Google Chrome 或 Edge 浏览器，在地址栏输入 `chrome://extensions/`。
3. 开启右上角的 **“开发者模式” (Developer mode)**。
4. 点击左上角的 **“加载已解压的扩展程序” (Load unpacked)**。
5. 选择包含 `manifest.json` 文件的本项目文件夹。
6. 在浏览器右上角扩展栏将 ACC 插件固定 (Pin)，方便随时使用。

### 📸 功能展示

#### 1. 注册与登录
密码要求：至少 8 个字符，且必须包含大写字母。

![注册与登录](docs/images/login_register.jpg)
*(注：请在 `docs/images/` 文件夹下放置注册与登录页面的截图，并确保文件名为 `login_register.jpg`)*

#### 2. 文本选择与保存
支持直接保存整段回答，或通过选中文本后弹出的悬浮按钮进行精准保存。

![保存文本](docs/images/saving_text.jpg)
*(注：请在 `docs/images/` 文件夹下放置聊天内保存与划词保存的截图，并确保文件名为 `saving_text.jpg`)*

#### 3. 仪表盘与批量操作
展示保存的网格卡片，支持重命名标题。可勾选多个卡片进行批量删除，或清空数据库。

![仪表盘管理](docs/images/dashboard_management.jpg)
*(注：请在 `docs/images/` 文件夹下放置仪表盘网格及批量操作截图，并确保文件名为 `dashboard_management.jpg`)*

#### 4. 智能溯源定位
在仪表盘点击卡片的“Source”按钮，会自动跳转到原网页，滚动至文本初始位置，并施加亮黄色高亮动画。

![溯源定位](docs/images/source_tracing.jpg)
*(注：请在 `docs/images/` 文件夹下放置网页跳转与高亮定位的截图，并确保文件名为 `source_tracing.jpg`)*

#### 5. 个性化设置（主题与字号）
支持网络测速，提供一键切换深色模式 (Dark Mode)，以及滑块控制全局界面字体大小。

![设置与主题](docs/images/settings_theme.jpg)
*(注：请在 `docs/images/` 文件夹下放置暗黑模式与设置页面的截图，并确保文件名为 `settings_theme.jpg`)*

#### 6. 锁屏与账号切换
支持锁定仪表盘保护隐私，或注销切换模拟账号。

![锁屏界面](docs/images/lock_screen.jpg)
*(注：请在 `docs/images/` 文件夹下放置锁屏页面的截图，并确保文件名为 `lock_screen.jpg`)*

### 👨‍💻 开发团队
**澳门科技大学 (MUST)**
*   刘雨坤
*   陶伟豪
*   吴嘉伟
*   王文轩
*   邓燊

### 📄 License
This project is for educational purposes. (MIT License / MUST Courseware)

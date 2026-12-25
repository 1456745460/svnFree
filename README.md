<div align="center">

<img src="src-tauri/icons/icon.png" alt="SVN Free" width="120" />

# SVN Free

**为 macOS 打造的轻量、免费 SVN 桌面客户端**

基于 Tauri 2 · Vue 3 · TypeScript · Rust，直接调用本机 `svn` 命令，无需任何服务端，即开即用。

[![Release](https://img.shields.io/github/v/release/1456745460/svnFree?style=flat-square&label=release)](https://github.com/1456745460/svnFree/releases)
[![Platform](https://img.shields.io/badge/platform-macOS%2010.15%2B-black?style=flat-square&logo=apple)](https://github.com/1456745460/svnFree/releases)
[![Tauri](https://img.shields.io/badge/Tauri-2.x-24C8DB?style=flat-square&logo=tauri)](https://tauri.app/)
[![Vue](https://img.shields.io/badge/Vue-3.x-42b883?style=flat-square&logo=vue.js)](https://vuejs.org/)
[![License](https://img.shields.io/badge/usage-free-3fb950?style=flat-square)](https://github.com/1456745460/svnFree)

[下载最新版本](https://github.com/1456745460/svnFree/releases) · [功能特性](#-功能特性) · [快捷键](#-快捷键) · [本地开发](#-本地开发)

</div>

---

![SVN Free 主界面](docs/screenshots/app-overview.png)

## ✨ 这是什么

SVN Free 是一个面向 macOS 的 SVN 图形客户端。它把常用的版本控制操作——浏览、对比、提交、更新、冲突解决、历史查看——收进一个三栏式界面里，同时完全复用你机器上的 `svn` 命令行与已有登录凭证，不额外维护仓库连接或账号配置。

- **零配置接入**：已有工作副本直接添加，或通过地址检出
- **原生体验**：Tauri 外壳，体积小、启动快，支持 Intel 与 Apple Silicon
- **中文友好**：强制 UTF-8 locale，兼容中文路径、中文提交信息
- **安全可控**：还原、删除等危险操作强制二次确认；未纳入版本控制的文件不提供还原

## 🚀 功能特性

### 🗂 工作副本管理
- 添加本地已有 SVN 工作副本，自动识别 `.svn`
- 通过 SVN 地址 `checkout` 检出到指定目录
- 工作副本重命名、从列表移除（不删除本地文件）
- 工作副本配置持久化保存在 `~/Library/Application Support/svn-free/workspaces.json`

### 📁 文件浏览
- **三种视图**：列表 / 图标 / **分栏（默认）**
- 分栏模式下可拖拽调整每栏宽度、面包屑跳转、双击进入目录
- 支持 `⌘` 多选、`Shift` 连续多选、空白处框选
- 显示 SVN 状态标记：`M` `A` `D` `R` `C` `?` `!` `~` 等
- 路径一键复制，文件图标跟随扩展名自动匹配 Material Icon Theme

### 👀 文件预览
- 代码 / 文本语法高亮（highlight.js）
- Markdown 支持 **渲染 / 源码** 双模式切换
- 图片缩略图预览，支持灯箱放大、滚轮缩放、拖拽查看
- 超大文件与二进制文件给出明确提示，避免卡顿

### 🔀 Diff 对比
- 分栏（Split）与统一（Unified）两种模式，切换后自动记忆
- 同步滚动、折叠未变更区域、行号显示、字号与字体可调
- 文件侧栏 + 增删行统计，冲突块快速跳转
- 自动过滤图片、Office、压缩包等二进制文件
- 超过 2 MB 或 2000 行的文件不加载文本 Diff，防止界面卡死
- 支持查看**工作副本变更**与**历史版本差异**

### 🧩 SVN 操作
| 操作 | 说明 |
| --- | --- |
| 更新 / 提交 | 实时输出进度日志，提交前可勾选变更项、查看全部 Diff |
| 还原 | 仅允许还原受版本控制的修改，操作前原生确认 |
| 添加 / 忽略 | 将未跟踪文件纳入版本控制或加入忽略列表 |
| 提交历史 | 查看提交列表、作者、时间、变更文件及该版本 Diff |
| 冲突解决 | 见下方「冲突解决」 |
| 锁定 / 解锁 | 支持批量操作 |
| Switch | 切换工作副本对应的仓库地址 |
| Clean | 清理工作副本锁定与残留状态 |
| Blame / Info / Proplist | 以输出窗口展示原始结果 |
| 导出补丁 | 生成当前变更的 Patch |
| 重命名 / 删除 | 区分「本地删除」与「SVN 删除」，避免误操作 |

### ⚔️ 冲突解决
- 更新或合并产生冲突后自动提示，使用独立窗口逐个处理
- 支持 **我的 / 对方 / 基准 / 当前工作文件** 四侧对比
- 支持整份采用或仅对冲突块采用（`mine-conflict` / `theirs-conflict`）
- 冲突未全部解决前不允许提交

### 🎨 界面与布局
- 左侧工作副本、中间文件区、右侧预览区三栏布局
- 侧栏与预览区宽度可自由拖拽调整并自动记忆
- 预览区可收起为窄条，专注文件浏览
- 原生右键菜单，按文件状态动态显示可用操作

## ⌨️ 快捷键

| 快捷键 | 功能 |
| --- | --- |
| `⌘ R` | 刷新当前目录 |
| `⌘ U` | 更新当前工作副本 |
| `⌘ Enter` | 打开提交窗口 |
| `⌘ ⇧ C` | 查看本地变更 |
| `⌘ ⇧ H` | 查看提交历史 |
| `⌘ ⇧ K` | 打开冲突解决窗口 |
| `Esc` | 关闭弹窗 / 菜单 / 冲突窗口 |

## 📦 安装使用

1. 前往 [Releases](https://github.com/1456745460/svnFree/releases) 下载对应的 `.dmg`
   - Apple Silicon（M 系列）：`SVN-Free_*_aarch64.dmg`
   - Intel 芯片：`SVN-Free_*_x64.dmg`
2. 打开 DMG，将 **SVN Free.app** 拖入「应用程序」
3. 首次打开若提示未签名，请在「系统设置 → 隐私与安全性」中点击「仍要打开」

### 提示「已损坏，无法打开」怎么办

应用未经过 Apple 公证，macOS 可能提示 **「SVN Free 已损坏，无法打开，你应该将它移到废纸篓」**。这不是安装包损坏，执行以下命令移除隔离属性即可：

1. 打开「终端」
2. 输入以下命令（先不要回车）：

   ```bash
   sudo xattr -cr 
   ```

3. 将「应用程序」中的 **SVN Free.app** 拖入终端窗口，路径会自动补全，例如：

   ```bash
   sudo xattr -cr /Applications/SVN\ Free.app
   ```

4. 按回车，输入开机密码（输入时不会显示），完成后即可正常打开应用。

> 如果提示的是「无法验证开发者」，可右键点击应用选择「打开」，或在「系统设置 → 隐私与安全性」中点击「仍要打开」。

### 环境要求

- macOS 10.15+
- 系统已安装 `svn` 命令行（Xcode Command Line Tools 或 `brew install subversion`）
- 应用会自动探测 `/opt/homebrew/bin/svn`、`/usr/local/bin/svn` 及登录 shell 中的 `PATH`

## 🛠 本地开发

```bash
# 安装依赖
npm install

# 启动前端开发服务器
npm run dev

# 启动 Tauri 桌面开发模式
npm run tauri dev

# 构建 macOS 应用与 DMG
npm run tauri build

# 指定架构构建
npm run tauri build -- --target aarch64-apple-darwin
npm run tauri build -- --target x86_64-apple-darwin
```

构建产物位于 `src-tauri/target/<target>/release/bundle/dmg/`。

### 技术栈

- **前端**：Vue 3 + TypeScript + Vite 6
- **桌面**：Tauri 2（Rust）
- **差异引擎**：`diff` + 自研行级对齐与分块折叠
- **高亮 / 渲染**：highlight.js、marked
- **图标**：material-icon-theme
- **Rust 侧**：`serde`、`quick-xml`、`base64`、`uuid`、`chrono`

### 项目结构

```
.
├── src/                     # Vue 前端
│   ├── api/svn.ts           # Tauri invoke 封装
│   ├── components/          # 文件树、Diff、冲突解决、弹窗等
│   ├── utils/               # diff 引擎、高亮、状态与文件树工具
│   ├── types.ts             # 公共类型定义
│   └── App.vue              # 主界面与状态管理
├── src-tauri/               # Rust 后端
│   └── src/
│       ├── svn.rs           # svn 命令调用与结果解析
│       ├── workspace.rs     # 工作副本配置持久化
│       └── lib.rs           # Tauri 命令注册
├── docs/screenshots/        # 界面截图
├── scripts/                 # 构建辅助脚本
└── .github/workflows/       # GitHub Actions 自动发布
```

## 📤 发布流程

仓库已配置 GitHub Actions 自动发布：推送 `v*` 标签（如 `v1.1.0`）后，会在 macOS Runner 上分别构建 Apple Silicon 与 Intel 两个架构的 DMG，并自动创建 / 更新对应的 GitHub Release 附件。

```bash
# 1. 更新版本号（package.json / src-tauri/tauri.conf.json / src-tauri/Cargo.toml）
# 2. 提交变更并打标签
git tag v1.1.0
git push origin main v1.1.0
```

也可以手动在 GitHub Actions 页面触发 `Release` 工作流并填写已有标签。

## 📄 说明

本项目为个人自用工具，基于本机 `svn` 命令工作，不提供仓库托管、服务端或账号管理功能。使用中产生的任何数据变更均直接作用于你的本地工作副本，请按需做好备份。

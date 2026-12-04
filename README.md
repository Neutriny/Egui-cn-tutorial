# Egui 中文教程

这是一个关于 egui 的中文教程项目，使用 [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) 构建静态网站。

## 项目介绍

egui是一个用纯 Rust 编写的即时模式 GUI 库，具有以下特点：

- **简单**：写法直白，没有回调、没有信号槽
- **快速**：debug 构建下也能达到 60 FPS
- **可移植**：同一份代码能编译成桌面程序，也能编译成网页（WebAssembly）

创建这个 Github 仓库的缘由：

我正在开发一些需要画面实时更新的软件，于是了解到 Egui 这个即时模式的 GUI 框架。Egui 是有文档的（ https://docs.rs/egui/latest/egui/ ），但全英文让我理解起来十分费劲。网上也没有找到完整、分章节、成体系的现成中文文档，只有“Egui 初体验”这种标题的帖子和官方 README 的中文翻译，显然是不够的。于是我决定自己维护一个中文文档。我一开始什么也不知道，就让 AI 把整个 Egui 的 Github 仓库看一遍，总结出一套文档。这样我就能理解这个 GUI 框架了，也就有能力自己完善这个文档，很好的正向循环。

### 📖 内容来源

本指南预估超过 90% 由 AI 读取 Egui 源码并理解后编写。我本人以优化语言表达和补充示例代码为主。

## 目录结构

```
Egui中文教程/
├── mkdocs.yml         # MkDocs 配置文件
├── docs/              # Markdown 源文件目录
│   ├── stylesheets/   # 自定义样式
│   │   └── extra.css
│   ├── chapter_1.md   # 第一章 认识 egui
│   ├── chapter_2.md   # 第二章 快速开始
│   ├── chapter_3.md   # 第三章 即时模式 GUI
│   ├── chapter_4.md   # 第四章 核心概念
│   ├── chapter_5.md   # 第五章 内置控件
│   ├── chapter_6.md   # 第六章 布局
│   ├── chapter_7.md   # 第七章 容器：面板、窗口与滚动区
│   ├── chapter_8.md   # 第八章 文本编辑
│   ├── chapter_9.md   # 第九章 图片
│   ├── chapter_10.md  # 第十章 字体与样式
│   ├── chapter_11.md  # 第十一章 自定义控件
│   ├── chapter_12.md  # 第十二章 eframe 与后端集成
│   └── chapter_13.md  # 第十三章 实战技巧与常见问题
├── examples/          # 示例代码调试环境（eframe + egui 的 cargo crate，不参与站点构建）
└── site/              # 构建输出目录（已自动生成）
```

## 调试示例代码

教程里的代码想自己运行一遍，可以用 `examples/` 这个迷你 cargo 项目（只依赖 `eframe` / `egui` ，不影响 MkDocs 构建）：

```sh
cd examples
cargo check     # 只编译检查，改完片段先跑这个
cargo run       # 开窗口看效果
```

## 构建方式

### 前置条件

1. 安装 [uv](https://docs.astral.sh/uv/getting-started/installation/)：

```bash
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 构建步骤

1. 克隆仓库：

```sh
git clone https://github.com/Neutriny/Egui-cn-tutorial.git
cd Egui-cn-tutorial
```

2. 构建静态网站：

```sh
uv sync
uv upgrade
uv run mkdocs build
```

构建完成后，静态文件将输出到 `site/` 目录。

3. 本地预览：

```sh
uv run mkdocs serve
```

启动本地服务器，默认地址为 `http://localhost:8000`。

### 部署到 GitHub Pages

本项目已配置 GitHub Actions 自动部署。当推送到 `main` 分支时，会自动构建并部署到 GitHub Pages。

在线访问地址：https://neutriny.github.io/Egui-cn-tutorial/

## 参与贡献

欢迎提交 Issue 和 Pull Request 来改进本项目。

## 更新说明

我会不定时让 AI 读取 Egui 仓库最近的改动，在文档中添加新增的 API，移除已废弃的 API。始终跟进 Egui 的最新版本。

## 相关链接

- [egui 官方仓库](https://github.com/emilk/egui)
- [egui 官方文档](https://docs.rs/egui)
- [MkDocs Material 官方文档](https://squidfunk.github.io/mkdocs-material/)
- [eframe 官方文档](https://docs.rs/eframe)

## 许可证

本项目采用 [Unlicense](https://unlicense.org/) 许可证（公共领域贡献）。
具体条款请参阅 [LICENSE](LICENSE) 文件。


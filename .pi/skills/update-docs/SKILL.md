---
name: update-docs
description: 维护 Egui 中文教程（MkDocs Material 文档站）的章节内容与示例代码：新增/修改章节、跟随 egui 版本升级更新 Rust 代码片段与版本引用、修链接与锚点警告、本地构建校验与发布。当用户要求编辑 docs/chapter_*.md、更新教程里的示例代码、同步 README「更新说明」或处理 mkdocs 构建警告时使用。
---

# 更新 Egui 中文教程文档

本仓库**只有文档，没有可编译的 Rust 代码**。所有示例代码都以 Markdown 代码块的形式内嵌在
`docs/chapter_*.md` 里，所以「更新示例代码」= 改 Markdown 里的代码块，并用一个临时的
cargo 工程验证它们能编译。任何真实产物都在 `site/`（已在 `.gitignore`，**不要手改**）。

## 快速事实

| 项           | 值                                                                                             |
| ------------ | ---------------------------------------------------------------------------------------------- |
| 站点         | Egui中文教程，<https://neutriny.github.io/Egui-cn-tutorial/>                                   |
| 构建         | Python 3.14+ / mkdocs-material ≥ 9.7.7 / uv 管理依赖（`pyproject.toml` + `uv.lock`）           |
| 章节         | `docs/chapter_1.md` … `docs/chapter_13.md`，导航在 `mkdocs.yml` 的 `nav:`                      |
| 首页         | `docs/index.md` 只做 JS 跳转到 `./chapter_1/`，已在 `not_in_nav: index.md` 声明                |
| 样式         | `docs/stylesheets/extra.css`；图标 `docs/assets/favicon*.{png,ico}`                            |
| 当前追踪版本 | egui 0.37.0，commit `841a328ba2dd8f6996beb7189ebb7fc00e668a2a`（2026-10-15，最低 Rust 1.95）       |

命令（在仓库根目录）：

```sh
uv sync
uv run mkdocs serve      # 预览 http://127.0.0.1:8000/Egui-cn-tutorial/
uv run mkdocs build
uv run mkdocs build --strict
```

`mkdocs serve` 会热重载 `docs/` 与 `mkdocs.yml`；配置没生效就 Ctrl+C 重启。

## 章节写作规范

- 每章唯一 H1：`# 第X章 标题`；小节 `## X.Y 标题`（`4.5`、`10.12` 这种两段式，标题里不重复章节号）。
- 章末可选 `## X.YZ 小结`，用小节号加 `小结`（见 `docs/chapter_10.md` 10.14、`docs/chapter_11.md` 11.9）。
- **不写 YAML frontmatter**（本仓所有章节都没有），标题自己就是 H1。
- 代码块必须标语言：`rust` / `shell` / `toml` / `text`。片段要能单独读懂，省略处用 `// ...`，
  不要把整个工程样板塞进章节。
- 引用官方源码时写确切相对路径（`crates/egui/src/widgets/button.rs`、
  `crates/egui_demo_lib/src/demo/toggle_switch.rs`、`examples/custom_3d_glow/`），别写「源码里」。
- 提示用 `>` 引用块（现有风格），也可以直接用已启用的扩展：`admonition`、`pymdownx.details`、
  `pymdownx.tabbed`（`=== "Tab"`）、`pymdownx.superfences`、`attr_list`。
- 风格是「短句 + 表格 + 结论先行」，不要写成学术论文；一句话能说清就别堆段落。

## 交叉链接与锚点（最容易踩）

- 同级页面互链直接写文件名：`[第十章](chapter_10.md)`。
- 带锚点必须 `文件名#锚点`：`[第十章](chapter_10.md#102-加中文字体)`。
  **少写 `#` 会被当成文件名** → `WARNING ... link 'chapter_10.md02-…' but the target is not found`。
- 锚点生成规则：`mkdocs.yml` 里 toc 用的是 Unicode slugify
  （`!!python/object/apply:pymdownx.slugs.slugify` + `kwds: {case: lower}`），**这是有意为之，不要
  "清理" 掉**——没有它，中文标题的锚点会被默认 slugify 整段丢弃。规则：

  | 标题 | 锚点 |
  | --- | --- |
  | ``## 4.5 `Sense`：控件感知什么交互`` | `#45-sense控件感知什么交互` |
  | `## 10.2 加中文字体` | `#102-加中文字体` |

  即：小写、去反引号、去 `.` `：` 等标点、空格转 `-`，中文原样保留。
- 新增页面**必须**加进 `mkdocs.yml` 的 `nav:`，否则出 `INFO ... not included in the "nav"`；
  确实不该进导航的页面写进顶层 `not_in_nav:`（paths 相对 `docs/`）。
- 改完扫一遍：`rg -n '\.md#' docs/`，确认每个锚点都能按上表规则对上目标标题。

## 更新示例代码（核心流程）

1. **先定位**：`` rg -n '^```rust' docs/ ``，看清要改的片段属于哪一章、讲的是哪个 API。
2. **拿依据**（别凭记忆改 API）：egui 官方仓库 `https://github.com/emilk/egui`，
   查 `crates/egui/CHANGELOG.md`、`crates/eframe/CHANGELOG.md`，或
   `git clone` 后 `git log <旧commit>..<新commit> -- crates/egui/src`。确认签名/枚举/方法名的新形态。
   **连 shell 都没有时**（有的会话只给 read/edit/write）：直接读本地 vendored 源码核对签名，路径形如
   `~/.cargo/registry/src/index.crates.io-*/egui-0.37.0/src/**`、`epaint-0.37.0/`、`eframe-0.37.0/`；
   `Cargo.toml` 里能直接读到 `[features]`。别忘了 `rg` 不到的东西（如 `pub type WidgetType = Role;`）
   要读 `lib.rs` 才能发现它其实还在、只是被 `#[deprecated]`。
3. **在仓库里的 `examples/` 验证**（已建好，就是一个 eframe 调试环境；以前那种“仓库外建临时 crate”不再需要）：

   ```sh
   cd examples
   cargo check            # 最快，先把片段粘进 src/bin/playground.rs 再跑这个
   cargo run              # 真要开窗口看效果
   ```

   `examples/Cargo.toml` 的 `eframe` / `egui` 版本必须和 `docs/chapter_2.md` 2.1 写的一致（现在是 `0.37`）。
   它的 `target/` 已由 `examples/.gitignore` 忽略；`Cargo.lock` 对 bin crate 建议提交。
   `examples/` 不会被 MkDocs 打包（`docs_dir` 只指 `docs/`），所以不会影响构建。

   少量验证性的尝试可以写成 `examples/src/bin/<名字>.rs`（同一 crate 共享依赖，不会重复下载），
   验证完删掉；只想快速确认一个 API 拼写时，直接贴进 `src/lib.rs` 的注释区或 `playground.rs` 跑 `cargo check`。

   `examples/src/bin/playground.rs` 里把片段原样搬进来，只补末尾的收尾：
   ```rust
   use eframe::egui;

   // 片段里有 `ui` 时
   #[allow(dead_code)]
   fn snippet_ui(ui: &mut egui::Ui, name: &mut String, age: &mut u32) {
       /* docs/chapter_X.md 的 rust 片段原样粘贴 */
   }

   // 片段里有 `ctx` 时
   #[allow(dead_code)]
   fn snippet_ctx(ctx: &egui::Context) {
       /* ... */
   }

   fn main() { /* 完整程序片段（chapter_2、chapter_12 的 main）放这里 */ }
   ```

   片段里用到的 `name`/`age`/`self.xxx` 等，按上下补成本地变量或参数；`ui`/`ctx` 一律走形参。
4. **编译校验**（都在 `examples/` 里）：

   ```sh
   cargo check --all-targets      # 桌面路径，最快
   rustup target add wasm32-unknown-unknown
   cargo check --target wasm32-unknown-unknown   # 涉及网页 / wasm 的片段
   ```

5. **回填并只改坏掉的部分**：API 变了就照新签名写，风格别顺手重写。已发生过的典型变化：
   - `eframe::App` 从单个 `update(ctx, frame)` 拆成 `logic(&mut self, ctx, frame)` +
     `ui(&mut self, ui: &mut egui::Ui, frame)`（见 `docs/chapter_12.md` 12.2，`docs/chapter_2.md` 2.3）。
     `App::ui` 拿到的是**没有 margin/背景的根 `Ui`**，所以片段通常要套
     `egui::CentralPanel::default().show(ui, |ui| { … })`。
   - 加字体：`ctx.add_font(FontInsert::new(...))` 追加 vs `ctx.set_fonts(FontDefinitions{..})` 整体替换
     （`docs/chapter_10.md` 10.2 / 10.3，13.12 有「重新设置字体不生效」的坑）。
   - 圆角等类型改名（`Rounding` → `CornerRadius` 一类）时，改标题、正文、表格、小结里的每一处。
   - **0.36 → 0.37 的坑（已在 13.12 迁移表里）**：`.rounding(Rounding::same(4.0))` → `.corner_radius(CornerRadius::same(4))`
     （`u8`）；`Frame::none()` → `Frame::NONE`（常量，`none()` 已删）；`egui::menu::bar(ui, …)` →
     `egui::MenuBar::new().ui(ui, …)`；`egui::popup::popup_above_or_below_widget(..)` + `AboveOrBelow` 全部删除 →
     `egui::Popup::from_response(&resp).open_bool(&mut open).align(RectAlign::BOTTOM_START).show(|ui| …)`；
     `WidgetInfo::button/label` 删除 → `WidgetInfo::labeled(Role::Button, enabled, …)`，`WidgetType` → `egui::Role`
     （变体名也变了：`Checkbox` → `CheckBox`）；`Id::new` → `Id::unique`（或 `IdSalt::new`），面板第一个参数是 `impl AsIdSalt`；
     `Ui::id()` → `Ui::scope_id()`；`EventFilter` 没有任何常量，写结构体字面量。
     另外 `egui` 的 `default = []`（`default_fonts` 不再是默认 feature，`eframe` 仍默认开）。
6. **同步版本引用**（跟着同一次提交改，别留下漂移）：
   - `docs/chapter_2.md` 2.1 的 `Cargo.toml` 片段：`eframe = "0.37"` / `egui = "0.37"`。
   - `docs/chapter_12.md` 12.5 的 renderer feature 片段、`NativeOptions` 字段表。
   - `README.md`「更新说明」：提交 hash、日期、版本号、本次新增/修复条目列表。
7. **新能力落位**：新 API 写进对应章节而不是新开一章。例：`sync_window_theme` → `docs/chapter_10.md` 10.12；
   `extra_text_line_spacing` → 10.5 与 10.14 的表格；面板拖拽打开 → `docs/chapter_7.md`。

## 版本升级 checklist

- [ ] `README.md`「更新说明」：commit hash / 日期 / 版本 / 变更清单
- [ ] `rg -n '0\.3[0-9]' docs/ README.md` 查所有版本号写法
- [ ] 全章 grep 旧 API 名（`rg -n 'fn update\(|Rounding|set_fonts\(|Frame::none|menu::bar|popup_above_or_below|Id::new\(|WidgetType' docs/`）
- [ ] 新特性写进对应章节，并在该章小结表里补一行
- [ ] 示例代码在临时工程里 `cargo check` 通过（桌面 + wasm）
- [ ] `uv run mkdocs build --strict` 零输出
- [ ] `rg -n '\.md#' docs/` 确认锚点仍对得上

## 构建输出对照

| 输出 | 级别 | 原因 | 处理 |
| --- | --- | --- | --- |
| `link 'x.md…' but the target is not found` | WARNING | 链接少 `#` 或文件名拼错 | 改成 `x.md#锚点` 并核对标题 |
| `pages exist … not included in the "nav"` | INFO | 新页面没进 nav | 加 `nav:` 或 `not_in_nav:` |
| `does not contain an anchor '…'` | INFO | 锚点与标题不符（中文/标点/编号） | 按上表规则重算锚点 |
| `⚠ Warning from the Material for MkDocs team` | 提示 | Material 打印的 MkDocs 2.0 升级警告 | **忽略**，不要升 mkdocs 2.x / 不要为此改配置 |
| `Pi-lens yaml analysis unavailable` | 提示 | 本地没有 YAML LSP | 忽略，`mkdocs build` 才是权威校验 |

`--strict` 只把 WARNING 及以上当失败；想连 INFO 一起看就 `uv run mkdocs build 2>&1 | rg 'INFO|WARNING'`。

## 提交与发布

- 提交信息用约定式前缀：`docs(chapter_5): 补充 ComboBox 用法`、`docs(readme): 更新到 egui 0.37.0`。
- 推 `main` 后 GitHub Actions 自动构建并部署到 GitHub Pages；本地只需确认 `--strict` 通过，不要提交 `site/`。
- 新增依赖一律 `uv add <pkg>`（保持 `uv.lock` 同步），不要手改 lock 文件。

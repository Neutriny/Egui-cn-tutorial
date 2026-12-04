# 第十二章 eframe 与后端集成

egui 本身不知道怎么读输入、怎么画到屏幕。这件事由“集成（integration）”来做。本章讲官方的 `eframe`，以及怎么把 egui 嵌入到现有引擎里。

> 本章所有签名、字段、默认值都对照 `eframe-0.37.0` / `egui-0.37.0` 源码核对过。引用的路径都相对于 crate 根目录，例如 `eframe-0.37.0/src/epi.rs`。

## 12.1 eframe 是什么

`eframe` 是官方框架，把 `egui` + `egui-winit`（输入）+ `egui_glow` 或 `egui-wgpu`（渲染）组装好。你写一份代码：

- **桌面**：编译成原生可执行文件（`cargo run`）。
- **网页**：编译成 WebAssembly，在浏览器里跑。

`eframe` 名字里的 “frame” 有两个意思：你的应用所在的“框” + framework（框架）。`eframe` 是框架，`egui` 是库。

## 12.2 eframe::App trait

实现这个 trait 就是一个 egui 应用（源码：`eframe-0.37.0/src/epi.rs`）：

```rust
pub trait App {
    fn logic(&mut self, ctx: &egui::Context, frame: &mut Frame) { /* 默认空 */ }

    fn ui(&mut self, ui: &mut egui::Ui, frame: &mut Frame);

    fn save(&mut self, _storage: &mut dyn Storage) {}
    fn on_exit(&mut self) {}
    fn auto_save_interval(&self) -> std::time::Duration { Duration::from_secs(30) }
    fn clear_color(&self, _visuals: &egui::Visuals) -> [f32; 4] { /* ... */ }
    fn persist_egui_memory(&self) -> bool { true }
    fn raw_input_hook(&mut self, _ctx: &egui::Context, _raw_input: &mut egui::RawInput) {}
}
```

只有 `ui` 必须实现，其余都有默认实现：

| 方法                  | 什么时候被调用                                                                     | 说明                                                                                                                       |
| --------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `logic`               | 每次 `ui` 之前；窗口被隐藏（最小化/被遮挡）但有人 `request_repaint` 时也会单独调用 | **不能**在里面画 UI。用来更新状态、读输入、调 `ctx.request_repaint`。                                                      |
| `ui`                  | 每帧，只针对根视口                                                                 | `ui` 参数是根 `Ui`，**没有** margin 和背景，建议先套 `CentralPanel`。                                                      |
| `save`                | 每隔 `auto_save_interval` 一次，退出时再一次                                       | 只有开了 `persistence` feature 才会调用。                                                                                  |
| `on_exit`             | 退出时调用一次，在最后一次 `save` 之后                                             | 开了 `glow` feature 时签名变成 `on_exit(&mut self, _gl: Option<&glow::Context>)`。                                         |
| `auto_save_interval`  | 查询                                                                               | 默认 30 秒。                                                                                                               |
| `clear_color`         | 每帧                                                                               | 清屏色，返回 `[f32; 4]`，是 **gamma 空间**的 0~1 值（可用 `Color32::to_normalized_gamma_f32`）。默认是带一点透明度的深灰。 |
| `persist_egui_memory` | 存档时                                                                             | 是否把 `egui::Memory`（窗口位置、折叠状态等）一起存，默认 `true`。                                                         |
| `raw_input_hook`      | egui 处理输入之前                                                                  | 修改/过滤原始输入，可以做按键拦截或虚拟键盘。                                                                              |

另外还有一个只在 `wasm32` 下存在的 `as_any_mut`，需要从 JS 访问 App 时才实现。

> 注意：旧版 eframe 的 `update(ctx, frame)` 在 0.34 被 `logic` + `ui` 取代。这是为了分离“状态更新”和“UI 绘制”。`ui` 拿到的是 `&mut Ui`，而 `Ui` 可以直接当 `Context` 用（`ui.input(..)`、`ui.request_repaint()`）。

## 12.3 启动

### 桌面

```rust
fn main() -> eframe::Result {
    let options = eframe::NativeOptions {
        viewport: egui::ViewportBuilder::default()
            .with_inner_size([800.0, 600.0])
            .with_title("My App"),
        ..Default::default()
    };
    eframe::run_native(
        "My App",
        options,
        Box::new(|cc| {
            // cc.egui_ctx 可以在这里设置字体、样式
            Ok(Box::new(MyApp::new(cc)))
        }),
    )
}
```

`run_native` 返回 `eframe::Result`，是 `Result<T = (), E = eframe::Error>` 的别名。返回它给 `main` 即可。

第一个参数 `app_name` 有两个兜底用处：没设窗口标题时当标题；没设 `with_app_id` 时当 app id（Wayland 的 app id、存档目录名）。

`cc` 是 `&eframe::CreationContext`，常用字段：

| 字段                | 类型                             | 说明                                                    |
| ------------------- | -------------------------------- | ------------------------------------------------------- |
| `egui_ctx`          | `egui::Context`                  | 在这里设字体、样式（`set_fonts`、`set_global_style`）。 |
| `storage`           | `Option<&dyn Storage>`           | 读存档，需要 `persistence` feature，否则恒为 `None`。   |
| `integration_info`  | `IntegrationInfo`                | 运行环境信息。                                          |
| `gl`                | `Option<Arc<glow::Context>>`     | 仅 `glow` feature + `Renderer::Glow`。                  |
| `wgpu_render_state` | `Option<egui_wgpu::RenderState>` | 仅 `wgpu` feature + `Renderer::Wgpu`。                  |

只想快速出个窗口、不需要存自定义数据时，可以用更简单的 `run_ui_native`（源码：`eframe-0.37.0/src/lib.rs`）：

```rust
fn main() -> eframe::Result {
    let mut name = "Arthur".to_owned();
    eframe::run_ui_native("My egui App", eframe::NativeOptions::default(), move |ui, _frame| {
        egui::CentralPanel::default().show(ui, |ui| {
            ui.text_edit_singleline(&mut name);
        });
    })
}
```

### 网页

`WebRunner::start` 的第一个参数是 `web_sys::HtmlCanvasElement`，**不是**元素 id 字符串。下面的写法来自 `eframe-0.37.0/src/lib.rs` 的文档示例：

```rust
use eframe::wasm_bindgen::{self, prelude::*};

/// 给 JavaScript 用的句柄
#[wasm_bindgen]
pub struct WebHandle {
    runner: eframe::WebRunner,
}

#[wasm_bindgen]
impl WebHandle {
    #[wasm_bindgen(constructor)]
    pub fn new() -> Self {
        Self { runner: eframe::WebRunner::new() }
    }

    /// 从 JavaScript 调一次来启动应用
    #[wasm_bindgen]
    pub async fn start(&self, canvas: eframe::web_sys::HtmlCanvasElement) -> Result<(), JsValue> {
        self.runner
            .start(canvas, eframe::WebOptions::default(), Box::new(|cc| Ok(Box::new(MyApp::new(cc)))))
            .await
    }

    /// 可选：关闭并释放资源
    #[wasm_bindgen]
    pub fn destroy(&self) {
        self.runner.destroy();
    }
}
```

HTML 里放一个 `<canvas id="the_canvas_id">`，JS 里 `new WebHandle().start(document.getElementById("the_canvas_id"))`。`WebRunner` 还有 `has_panicked()`、`panic_summary()`、`app_mut::<MyApp>()` 等方法。完整模板看 <https://github.com/emilk/eframe_template>。

> 网页部分只能在 `wasm32-unknown-unknown` 目标下编译，本机没有这个目标，所以这段代码没有跑过编译，仅与 0.37.0 源码里的签名逐项对过。

## 12.4 NativeOptions 重要字段

`NativeOptions` 只在非 wasm 目标下存在，每个字段都有默认值，所以一般写 `..Default::default()`：

| 字段                                    | 类型                           | 默认值              | 说明                                                                                                               |
| --------------------------------------- | ------------------------------ | ------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `viewport`                              | `egui::ViewportBuilder`        | `default()`         | 窗口设置：标题、大小、图标等。                                                                                     |
| `multisampling`                         | `u16`                          | `0`                 | MSAA，必须是 2 的幂，`0` 关闭。egui 自己用 feathering 抗锯齿，嵌 3D 才需要。                                       |
| `depth_buffer`                          | `u8`                           | `0`                 | 深度缓冲位数。                                                                                                     |
| `stencil_buffer`                        | `u8`                           | `0`                 | 模板缓冲位数。                                                                                                     |
| `renderer`                              | `Renderer`                     | 见 12.5             | `Glow` 或 `Wgpu`。只有开了 `glow` 或 `wgpu` feature 才有这个字段。                                                 |
| `run_and_return`                        | `bool`                         | `true`              | 关掉主窗口后 `run_native` 是否**返回**（`true`，之后可以继续跑你的代码）还是直接退出进程（`false`）。              |
| `centered`                              | `bool`                         | `false`             | 启动时窗口居中。Wayland 不支持。                                                                                   |
| `persist_window`                        | `bool`                         | `true`              | 是否保存/恢复窗口位置和大小（需 `persistence`）。                                                                  |
| `persistence_path`                      | `Option<PathBuf>`              | `None`              | 存档文件的路径，见 12.8。                                                                                          |
| `system_font_fallback`                  | `bool`                         | `true`              | 缺字时按需加载系统字体（需 `system_fonts` feature），见第十章。                                                    |
| `dithering`                             | `bool`                         | `true`              | 抖动，减轻渐变色带。                                                                                               |
| `clipboard_shortcuts`                   | `bool`                         | `true`              | 是否把 Ctrl/Cmd+X/C/V 翻译成 `Event::Cut/Copy/Paste`。设成 `false` 就要自己处理，`TextEdit` 也不再响应这些快捷键。 |
| `glow_options`                          | `egui_glow::GlowConfiguration` | `default()`         | 仅 `glow` feature。                                                                                                |
| `wgpu_options`                          | `egui_wgpu::WgpuConfiguration` | 低延迟 surface 配置 | 仅 `wgpu` feature。                                                                                                |
| `event_loop_builder` / `window_builder` | `Option<..Hook>`               | `None`              | 平台相关定制的回调；`clone()` 时不会被复制。                                                                       |

源码：`eframe-0.37.0/src/epi.rs`。

网页用的是另一个结构 `eframe::WebOptions`（只在 `wasm32` 下存在）：

| 字段                                                 | 默认值                          | 说明                                               |
| ---------------------------------------------------- | ------------------------------- | -------------------------------------------------- |
| `renderer` / `glow_options` / `wgpu_options`         | 同上                            | 与桌面一致。                                       |
| `depth_buffer`                                       | `0`                             | WebGL 下未使用。                                   |
| `webgl_context_option`                               | `WebGlContextOption::BestFirst` | 仅 `glow`：优先 WebGL2。                           |
| `dithering`                                          | `true`                          |                                                    |
| `should_stop_propagation` / `should_prevent_default` | 全返回 `true`                   | 决定 egui 处理的网页事件是否继续传给页面其余部分。 |
| `max_fps`                                            | `None`                          | 人为限帧，省资源。                                 |

`ViewportBuilder` 上的常用方法：

```rust
egui::ViewportBuilder::default()
    .with_inner_size([800.0, 600.0])
    .with_min_inner_size([400.0, 300.0])
    .with_title("My App")
    .with_resizable(true)
    .with_maximized(false)
    .with_fullscreen(false)
    .with_decorations(true)       // 是否有 OS 标题栏
    .with_transparent(false)
    .with_app_id("com.example.myapp")  // 存档目录名；Wayland 的 app id
    .with_icon(egui::IconData::default())
```

还有这些（都已核对存在）：

| 方法                                                                  | 说明                                                                  |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `with_max_inner_size`                                                 | 最大尺寸。                                                            |
| `with_position`                                                       | 初始位置。                                                            |
| `with_always_on_top()`                                                | 置顶，**不带参数**。想要别的层级用 `with_window_level(WindowLevel)`。 |
| `with_visible` / `with_active`                                        | 初始是否可见 / 是否抢焦点。                                           |
| `with_taskbar`                                                        | 是否出现在任务栏。                                                    |
| `with_close_button` / `with_minimize_button` / `with_maximize_button` | 控制标题栏按钮。                                                      |
| `with_drag_and_drop`                                                  | 是否接收拖入文件（Windows 上关掉后 `dropped_files` 恒为空）。         |
| `with_mouse_passthrough`                                              | 鼠标穿透。                                                            |
| `with_fullsize_content_view` 等                                       | macOS 自绘标题栏相关。                                                |

> `with_icon` 接收 `impl Into<Arc<IconData>>`。`IconData` 有三个字段：`rgba: Vec<u8>`（非预乘 alpha）、`width`、`height`。从 PNG 解码可以用 `eframe::icon_data::from_png_bytes(include_bytes!("icon.png"))`。不设图标时 eframe 会用一个默认的 egui 图标，想用系统默认图标就传 `IconData::default()`。

## 12.5 渲染器：glow vs wgpu

`eframe` 支持两种渲染后端：

- **wgpu**（WebGPU/Vulkan/Metal/DX12）：默认。性能更好，支持更现代的 GPU 特性。
- **glow**（OpenGL）：兼容性最好，老显卡或驱动不灵时可用。**不在**默认 features 里，要自己开。

只想要其中一个时，关掉默认 feature 再挑：

```toml
[dependencies]
# 只要 OpenGL：注意关掉默认后 default_fonts 也得自己补回来，否则没有字体
eframe = { version = "0.37", default-features = false, features = ["glow", "default_fonts"] }
# 只要 wgpu（和默认差不多，但去掉了 x11/wayland 等平台后端时要自己按平台补）
eframe = { version = "0.37", default-features = false, features = ["wgpu", "default_fonts"] }
```

两种写法在 Windows 上都 `cargo check` 通过。一旦写了 `default-features = false`，这些平台后端和字体都要你自己列清楚，否则会出现“没字体”“窗口起不来”这类怪问题。

`eframe 0.37` 的 `[features]`（源码：`eframe-0.37.0/Cargo.toml`）：

| feature                                             | 默认？ | 作用                                                                                   |
| --------------------------------------------------- | ------ | -------------------------------------------------------------------------------------- |
| `accesskit`                                         | ✅     | 屏幕阅读器支持。                                                                       |
| `clipboard`                                         | ✅     | 剪贴板。                                                                               |
| `default_fonts`                                     | ✅     | 内嵌默认字体（转发到 `egui/default_fonts`）。                                          |
| `links`                                             | ✅     | 点超链接时打开浏览器。                                                                 |
| `system_fonts`                                      | ✅     | 缺字时加载系统字体（含 CJK）。                                                         |
| `wayland` / `x11`                                   | ✅     | Linux 窗口系统后端。                                                                   |
| `web_screen_reader`                                 | ✅     | 网页端的朗读支持。                                                                     |
| `wgpu`                                              | ✅     | wgpu 渲染器（含 `egui-wgpu` 的默认 features）。                                        |
| `glow`                                              | ❌     | OpenGL 渲染器。                                                                        |
| `wgpu_no_default_features`                          | ❌     | 开 wgpu 但不带 `egui-wgpu` 的默认 features。                                           |
| `persistence`                                       | ❌     | 存档（见 12.8）；会引入 `serde` 和 `ron`。                                             |
| `inspection`                                        | ❌     | 开启后用环境变量 `EGUI_INSPECTION=1` 启动即可让外部工具检查界面（`egui_inspection`）。 |
| `experimental`                                      | ❌     | 转发到 `egui/experimental`。                                                           |
| `android-game-activity` / `android-native-activity` | ❌     | Android。                                                                              |

> `NativeOptions::renderer` 的默认值：只开了 `glow` 就是 `Glow`；只开了 `wgpu` 就是 `Wgpu`；**两个都开了默认选 `Wgpu`**，想用 OpenGL 就显式写 `renderer: eframe::Renderer::Glow`。

## 12.6 Frame

`eframe::Frame` 是当前帧的“环境”，`App::ui` 的第三个参数就是一个 `&mut eframe::Frame`。它能拿到：

| 方法                                                     | 返回                                                | 前提                      | 说明                                                                                     |
| -------------------------------------------------------- | --------------------------------------------------- | ------------------------- | ---------------------------------------------------------------------------------------- |
| `info()`                                                 | `&IntegrationInfo`                                  | —                         | 只有 `cpu_usage: Option<f32>`（上一帧 CPU 秒数，首帧 `None`）；网页下多一个 `web_info`。 |
| `storage()` / `storage_mut()`                            | `Option<&dyn Storage>` / `Option<&mut dyn Storage>` | `persistence`             | 直接读写自定义存档；没开 feature 时恒为 `None`。                                         |
| `winit_window()`                                         | `Option<&Arc<winit::window::Window>>`               | 仅桌面                    | 拿到 winit 窗口，无头测试时为 `None`。                                                   |
| `wgpu_render_state()`                                    | `Option<&egui_wgpu::RenderState>`                   | `wgpu` + `Renderer::Wgpu` | 自己写 wgpu 渲染回调时用。                                                               |
| `gl()`                                                   | `Option<&Arc<glow::Context>>`                       | `glow` + `Renderer::Glow` | OpenGL 上下文。                                                                          |
| `register_native_glow_texture(tex)`                      | `egui::TextureId`                                   | `glow`，仅桌面            | 把自己的 `glow::Texture` 变成 egui 能显示的纹理。                                        |
| `wgpu_surface_config()` / `set_wgpu_surface_config(..)`  |                                                     | `wgpu`                    | 读写 present mode、帧延迟等。                                                            |
| `is_web()`                                               | `bool`                                              | —                         | 是否跑在网页上，等价 `cfg!(target_arch = "wasm32")`。                                    |
| `set_traffic_lights_position(..)`                        |                                                     | —                         | macOS 自绘标题栏时摆放红黄绿按钮，其他平台什么都不做。                                   |
| `request_activation_token()` / `take_activation_token()` |                                                     | 仅桌面                    | Linux 下给子进程传焦点令牌，其他平台是空操作。                                           |

`Frame` 还实现了 `HasWindowHandle` / `HasDisplayHandle`（非 wasm）。

两个坑要记住：

- **`Frame` 上没有 `ctx()`**。要 `egui::Context`，从 `App::logic` 的参数拿，或者 `ui.ctx()`（`Ui` 也能直接当 `Context` 用）。
- **`Frame` 上没有 `close()`**。想关窗口要发命令：

```rust
ui.ctx().send_viewport_cmd(egui::ViewportCommand::Close);
```

> 0.37 的 `Frame` 里没有 `ctx()`、`close()`、`output_mut()`。`PlatformOutput`（光标、剪贴板、打开 URL）现在由 eframe 内部消费，你改成通过 `Context` 的接口去表达（`send_viewport_cmd`、`ctx.copy_text(..)` 等）。

## 12.7 多视口（多个原生窗口）

egui 支持“视口（viewport）”，也就是真正的操作系统多窗口（0.24 引入）。

```rust
ctx.show_viewport_deferred(
    egui::ViewportId::from_hash_of("second"),
    egui::ViewportBuilder::default().with_title("Second"),
    |ui, _class| {
        // 注意：回调拿到的是根 Ui，不是 Context
        egui::CentralPanel::default().show(ui, |ui| {
            ui.label("我在另一个 OS 窗口里");
        });
    },
);
```

要点：

- 回调签名是 `Fn(&mut Ui, ViewportClass) + Send + Sync + 'static`。`Context` **不是**独立的：子视口和主窗口共用同一个 `Context`，只是各有各的根 `Ui`。
- 要让视口保持显示，必须**每帧**都调用。
- 两种子视口：`show_viewport_deferred`（回调由后端以后调用，独立重绘，所以要用 `Arc<Mutex<..>>` 或通道和主窗口通信，最省 CPU）和 `show_viewport_immediate`（回调是 `FnMut`，立刻执行，写起来简单，但父子窗口会互相拖着重绘）。
- `ViewportClass` 是 `EmbeddedWindow` 时，说明后端不支持真窗口，这个“视口”被降级成了一个普通 egui `Window`。

需要后端支持（`eframe` 桌面版支持，web 不支持）。`Area`、`Window` 还是 egui 内部的浮动层，**不**是新 OS 窗口。源码文档：`egui-0.37.0/src/viewport.rs`。

## 12.8 持久化（存档）

开 `persistence` feature 后：

```toml
[dependencies]
eframe = { version = "0.37", features = ["persistence"] }
serde = { version = "1", features = ["derive"] }
```

eframe 会**自动**存：

- 窗口位置/大小（`NativeOptions::persist_window`，默认 `true`）。
- `egui::Memory`（滚动距离、折叠状态、窗口位置等；`App::persist_egui_memory`，默认 `true`）。

**你的 `App` 数据不会自动存。** 要自己在 `save` 里写，在创建时读回来：

```rust
#[derive(Default, serde::Deserialize, serde::Serialize)]
#[serde(default)]
struct MyApp {
    name: String,
    age: u32,
}

impl MyApp {
    fn new(cc: &eframe::CreationContext<'_>) -> Self {
        cc.storage
            .and_then(|storage| eframe::get_value(storage, eframe::APP_KEY))
            .unwrap_or_default()
    }
}

impl eframe::App for MyApp {
    fn save(&mut self, storage: &mut dyn eframe::Storage) {
        eframe::set_value(storage, eframe::APP_KEY, self);
    }
    // ...
}
```

`eframe::get_value` / `eframe::set_value` 用 RON 格式序列化，`eframe::APP_KEY` 是 `"app"`。`Storage` trait 本身只是一个字符串键值表：`get_string` / `set_string` / `remove_string` / `flush`。egui 自己占用 `"egui"`（Memory）和 `"window"` 两个键，你的键别和它们重名。

存档位置：

| 平台    | 默认路径                                                                                                   |
| ------- | ---------------------------------------------------------------------------------------------------------- |
| Windows | `%APPDATA%\<app_id>\data\app.ron`                                                                          |
| macOS   | `~/Library/Application Support/<app_id>/app.ron`（`app_id` 里的空白变成 `-`）                              |
| Linux   | `$XDG_DATA_HOME/<app_id>/app.ron`，没有就是 `~/.local/share/<app_id>/app.ron`（`app_id` 转小写、去掉空白） |
| 网页    | 浏览器 Local Storage                                                                                       |

`<app_id>` 是 `ViewportBuilder::with_app_id`，没设就用 `run_native` 的第一个参数。可以用 `eframe::storage_dir("My App")` 查最终目录。

> `NativeOptions::persistence_path` 的字段注释写的是“文件夹”，但 0.37.0 的实现（`native/glow_integration.rs`、`native/wgpu_integration.rs`）是把它**直接当 RON 文件路径**用，所以应该写成 `Some("data/my_app.ron".into())`，而不是一个目录。

## 12.9 自己写集成

如果你想把 egui 嵌进游戏引擎（bevy、miniquad、自定义引擎），不用 `eframe`。基本循环：

```rust
let mut ctx = egui::Context::default();

loop {
    let raw_input: egui::RawInput = gather_input();  // 1. 收集输入

    let full_output = ctx.run_ui(raw_input, |ui| {   // 2. 跑你的 UI 代码
        egui::CentralPanel::default().show(ui, |ui| {
            ui.label("Hello");
            if ui.button("Click").clicked() {}
        });
    });

    handle_platform_output(full_output.platform_output);  // 3. 处理输出（光标等）
    let clipped_primitives = ctx.tessellate(               // 4. tessellate 成三角形
        full_output.shapes,
        full_output.pixels_per_point,
    );
    paint(full_output.textures_delta, clipped_primitives); // 5. 画
}
```

四件事：

1. **输入**：把鼠标、键盘、屏幕大小塞进 `RawInput`。
2. **UI**：调用你的 UI 代码。
3. **输出**：处理 `PlatformOutput`（光标变化、剪贴板、打开 URL 等）。
4. **绘制**：把 `shapes` 转成三角形，自己用 OpenGL/wgpu 画。

`FullOutput` 的字段：

| 字段               | 用途                                                                            |
| ------------------ | ------------------------------------------------------------------------------- |
| `platform_output`  | 光标、剪贴板、打开 URL 等，交给你的平台层。                                     |
| `textures_delta`   | 本帧纹理增删（含字体纹理）。**画之前**先应用 `set`，**画完之后**再释放 `free`。 |
| `shapes`           | 要画的东西，用 `ctx.tessellate` 变成三角形。                                    |
| `pixels_per_point` | 本视口的缩放比，传给 `tessellate`。                                             |
| `viewport_output`  | 所有活跃视口；要支持多窗口就得按它开/关原生窗口。                               |

> 上面 `gather_input()`、`handle_platform_output()`、`paint()` 都是示意用的占位函数，你自己实现。`ctx.run_ui` 的最后一个参数直接给你根 `Ui`（签名：`Context::run_ui(&self, new_input: RawInput, impl FnMut(&mut Ui)) -> FullOutput`），`ctx.tessellate(shapes, pixels_per_point)` 的第二个参数是 `f32` 缩放比，不是整数。

参考实现：

- `crates/egui_glow/src/painter.rs`：OpenGL 渲染参考。
- `crates/egui-wgpu`：wgpu 渲染。
- `crates/egui-winit`：winit 事件转换。

## 12.10 渲染器排错

### 文字模糊

- 确认 `pixels_per_point` 设置正确（高 DPI 屏要 > 1）。
- 检查纹理采样是不是差了半个像素。换成最近邻采样试试。
- egui 默认会处理 `pixels_per_point`，桌面端 `egui-winit` 会自动读系统 DPI。

### 窗口太透明/太黑

egui 用**预乘 alpha**。混合函数必须是 `(ONE, ONE_MINUS_SRC_ALPHA)`。纹理采样器要 clamp（`GL_CLAMP_TO_EDGE`）。

egui 偏好 gamma 颜色空间混合：

- **不要**用 sRGB 感知的纹理（不要 `GL_SRGB8_ALPHA8`）。
- **不要**开 `GL_FRAMEBUFFER_SRGB`。
- 在 gamma 空间做纹理和顶点颜色乘法。

### 边缘锯齿

- 关闭背面剔除。
- 检查 `egui::epaint::TessellationOptions` 里的 `feathering`（默认 `true`，egui 的抗锯齿方式；用 `ctx.options_mut(|o| o.tessellation_options.feathering = true)` 改）。

## 12.11 第三方集成

社区已有的引擎集成（看 <https://github.com/emilk/egui/wiki/3rd-party-integrations>）：

- **bevy_egui**：bevy 引擎。
- **egui-miniquad**：miniquad。
- **egui_sdl2_gl**、**egui_glium** 等。

如果你用的引擎还没有集成，自己写一个也不难——上面四步就够。

## 12.12 小结

| 你要做什么         | 用什么                                                                |
| ------------------ | --------------------------------------------------------------------- |
| 写桌面/网页 app    | `eframe`                                                              |
| 嵌入 bevy/miniquad | 第三方集成（`bevy_egui` 等）                                          |
| 嵌入自己的引擎     | 直接用 `egui` + 自己写 4 步循环                                       |
| 多个 OS 窗口       | `ctx.show_viewport_deferred` / `show_viewport_immediate`              |
| 持久化             | 开 `persistence` feature + 实现 `App::save` + 在 `new` 里 `get_value` |
| 选渲染后端         | `wgpu`（默认，性能好）或 `glow`（需自己开 feature，兼容好）           |

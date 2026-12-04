# 第一章 认识 egui

## 1.1 egui 是什么

egui 是一个用纯 Rust 写的 GUI 库。它有三个特点：

1. **简单**：写法直白，没有回调、没有信号槽。
2. **快**：官方目标是 debug 构建下也能跑到 60 FPS。
3. **可移植**：同一份代码能编译成桌面程序，也能编译成网页（WebAssembly）。

它不依赖任何操作系统提供的控件，所有按钮、文字、窗口都是 egui 自己画出来的。所以它长得不像 Windows 或 macOS 的原生界面，但好处是外观跨平台一致。

egui 是一个**库**，而不是框架：它只负责布局和交互，不知道怎么读输入、怎么画到屏幕。我们需要一个“集成”来封装底层的渲染和事件处理逻辑。官方的集成框架是 eframe（底层用 `egui-winit` 处理输入，用 `egui-wgpu` 或 `egui_glow` 渲染），它让开发者可以专注于界面设计和功能实现。

> 本教程基于 **egui / eframe 0.37.0**。0.37 要求 Rust 1.95 或更新（egui 各 crate 自己用 edition 2024），而且 egui 还在快速迭代，换版本时 API 可能有破坏性改动。

## 1.2 egui 能做什么

按官方 README 列举的功能：

- **控件**：标签（label）、按钮、超链接、复选框、单选按钮、滑块、可拖动的数值、文本编辑、颜色选择器、加载动画（spinner）。
- **图片**：支持加载并显示。
- **布局**：水平、垂直、分列、自动换行。
- **文本编辑**：多行、复制粘贴、撤销、支持 emoji。
- **窗口**：可拖动、可缩放、可命名、可最小化、可关闭，自动定位与大小。
- **区域**：可缩放、垂直滚动、折叠标题、面板。
- **渲染**：线、圆、文字、凸多边形的抗锯齿渲染。
- **悬浮提示（tooltip）**：鼠标悬停时显示。
- **可访问性**：通过 AccessKit 支持屏幕阅读器。
- **可选文本**：标签里的文字可以被选中。

## 1.3 egui 适合谁用

- 你在用 Rust 写一个交互式程序，想加个简单界面。
- 你在写游戏，想在游戏里加个调试面板或设置界面。
- 你想写一个网页小程序，又不想用前端。

egui **不**适合：

- 不用 Rust 的人。
- 想要原生外观的人。
- 想要一次写好、以后无损升级的人（egui 还在快速迭代，新版本经常有破坏性改动）。

## 1.4 仓库结构

egui 是一个 monorepo，由多个 crate 组成。理解这些 crate 的分工很重要：

| crate                       | 作用                                                                                               |
| --------------------------- | -------------------------------------------------------------------------------------------------- |
| `emath`                     | 最基础的 2D 数学：`Vec2`、`Pos2`、`Rect`、`lerp`、`remap`。                                        |
| `ecolor`                    | 颜色类型。                                                                                         |
| `epaint`                    | 能变成带纹理三角形的 2D 形状和文字。                                                               |
| `epaint_default_fonts`      | 内嵌的默认字体。                                                                                   |
| `egui`                      | 主库。所有控件、布局、`Context`、`Ui`、`Response` 都在这里。只依赖 `emath` 和 `epaint`。           |
| `egui_extras`               | 在 `egui` 之上的附加功能，比如表格、图片加载器（`all_loaders` 等 feature）、日期选择器、语法高亮。 |
| `egui-winit`                | 把 [winit](https://crates.io/crates/winit) 的事件翻译给 egui。                                     |
| `egui_glow`                 | 用 [glow](https://github.com/grovesNL/glow)（OpenGL）把 egui 画出来。                              |
| `egui-wgpu`                 | 用 [wgpu](https://crates.io/crates/wgpu)（WebGPU）画。                                             |
| `egui_system_font_provider` | 0.37 新增：缺字时按需加载系统字体（`eframe` 桌面端默认启用）。                                     |
| `egui_inspection`           | 检查协议和插件，让外部工具读取界面并发送事件（`eframe` 的 `inspection` feature）。                 |
| `eframe`                    | 官方框架，把上面这些组装起来，让你写一份代码同时跑在桌面和网页。                                   |
| `egui_demo_lib`             | 演示代码，可以当参考。                                                                             |
| `egui_demo_app`             | 把 `egui_demo_lib` 打包成可执行程序或网页。                                                        |
| `egui_kittest`              | 基于 kittest 和 AccessKit 的测试框架。                                                             |

> 简单说：`emath`/`epaint` 是底层；`egui` 是核心；`eframe` 是让你能跑起来的框架。

折线图库 `egui_plot` **不在**这个仓库里：它从 0.23 起就拆成了独立 crate，2024 年 7 月又迁到了独立仓库 [emilk/egui_plot](https://github.com/emilk/egui_plot)。用它时要自己选和 `egui` 0.37 匹配的版本。

## 1.5 一段最小示例

```rust
ui.heading("My egui Application");
ui.horizontal(|ui| {
    ui.label("Your name: ");
    ui.text_edit_singleline(&mut name);
});
ui.add(egui::Slider::new(&mut age, 0..=120).text("age"));
if ui.button("Increment").clicked() {
    age += 1;
}
ui.label(format!("Hello '{name}', age {age}"));
```

这段改自官方 README，`ui` 是 `&mut egui::Ui`，`name: String`、`age: u32` 是你自己保存的状态（这段在 0.37 下编译检查过）。它做的事：添加标题，放一行（标签 + 文本框），放一个滑块，放一个按钮，按钮被点就 `age += 1`，最后显示问候语。

读这段代码你就明白 egui 的风格了：**你写 UI 的过程，就是 UI 真正在显示的过程**。没有“先创建按钮、再注册回调”这一套。下一章我们会从零跑起来。

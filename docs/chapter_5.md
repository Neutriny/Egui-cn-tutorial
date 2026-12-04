# 第五章 内置控件

egui 在 `crates/egui/src/widgets/` 下提供了一组内置控件。本章逐个过一遍。源码里的 `mod.rs` 是入口。

## 5.1 控件的两种写法

每个控件都有两种用法：

**简写**（直接调 `ui` 上的方法）：

```rust
if ui.button("Click me").clicked() { ... }
ui.label("Hello");
```

**完整写法**（构造 builder，再用 `ui.add`）：

```rust
if ui.add(egui::Button::new("Click me")).clicked() { ... }
ui.add(egui::Label::new(egui::RichText::new("Hello").color(egui::Color32::RED)));
```

简写等价于 `ui.add(Button::new(...))`。需要设置额外参数时用 builder 写法。

> 任何实现 `trait Widget` 的东西都能 `ui.add(...)`。`Widget` trait 长这样：
>
> ```rust
> pub trait Widget {
>     fn ui(self, ui: &mut Ui) -> Response;
> }
> ```

## 5.2 Label（标签）

显示一段文字。

```rust
ui.label("Hello world");
ui.label(egui::RichText::new("Red and big").color(egui::Color32::RED).size(20.0));
```

![1](./assets/c5/1.png)

`RichText` 是带样式的文字。常用方法：

| 方法                                    | 作用                                                          |
| --------------------------------------- | ------------------------------------------------------------- |
| `.color(c)`                             | 文字颜色（没有 `text_color`）                                 |
| `.background_color(c)`                  | 文字背景色                                                    |
| `.size(pt)`                             | 字号                                                          |
| `.strong()` / `.weak()`                 | 更亮 / 更淡的文字色（**不是**加粗；显式 `.color()` 后无效果） |
| `.italics()`                            | 斜体                                                          |
| `.underline()` / `.strikethrough()`     | 下划线 / 删除线                                               |
| `.monospace()`                          | 等宽字体                                                      |
| `.code()`                               | 等宽 + 背景                                                   |
| `.heading()` / `.small()`               | 切到 `Heading` / `Small` 样式                                 |
| `.raised()` / `.small_raised()`         | 上标（`small_raised` 同时缩小，`raised` 需配合 `small`）      |
| `.text_style(TextStyle::X)`             | 用样式表里预定义的样式（没有 `name`）                         |
| `.family(FontFamily)` / `.font(FontId)` | 指定字体族 / 完整字体                                         |
| `.extra_letter_spacing(pt)`             | 额外字间距                                                    |
| `.line_height(Some(pt))`                | 行高                                                          |

Label 的高级 builder：

```rust
ui.add(
    egui::Label::new("Some long text that might wrap")
        .truncate()                      // 截断而不是换行
        .show_tooltip_when_elided(true)  // 截断时悬浮显示完整文字
);

ui.add(egui::Label::new("可以框选复制吗？").selectable(false));
```

| 方法                                    | 作用                                                   |
| --------------------------------------- | ------------------------------------------------------ |
| `.wrap_mode(TextWrapMode)`              | 直接指定换行模式                                       |
| `.wrap()` / `.truncate()` / `.extend()` | 换行 / 截断 / 不换行也不截断（三者互斥，后调用的生效） |
| `.halign(Align)`                        | 多行文字的水平对齐                                     |
| `.selectable(bool)`                     | 是否允许用鼠标选中文字，默认 `true`                    |
| `.sense(Sense)`                         | 让标签可点击/拖拽（如 `Sense::click()`）               |
| `.show_tooltip_when_elided(bool)`       | 被截断时悬浮显示完整文字                               |

## 5.3 Button（按钮）

```rust
if ui.button("Save").clicked() {
    save();
}
```

`Button` builder：

```rust
ui.add(
    egui::Button::new("Save")
        .min_size(egui::vec2(80.0, 24.0))
        .fill(egui::Color32::from_rgb(0, 120, 200))
        .stroke(egui::Stroke::NONE)
        .corner_radius(egui::CornerRadius::same(4))
);
```

![2](./assets/c5/2.png)

其他 builder 方法：

| 方法                                         | 作用                                     |
| -------------------------------------------- | ---------------------------------------- |
| `.frame(bool)`                               | 是否画背景和边框，`false` 就是纯文字按钮 |
| `.frame_when_inactive(bool)`                 | 没悬停时是否画背景和边框                 |
| `.small()`                                   | 小号按钮（等价于 `ui.small_button`）     |
| `.selected(bool)`                            | 画成“选中”状态                           |
| `.sense(Sense)`                              | 额外感知拖拽等交互                       |
| `.wrap_mode(..)` / `.wrap()` / `.truncate()` | 文字换行 / 截断                          |
| `.shortcut_text(..)`                         | 右侧显示快捷键提示文字                   |
| `.left_text(..)` / `.right_text(..)`         | 在按钮左 / 右侧加文字                    |
| `.gap(f32)`                                  | 图标与文字之间的间距                     |
| `.image_tint_follows_text_color(bool)`       | 图标颜色是否跟随文字色                   |

另有几个构造函数：`Button::selectable(selected, text)`（可选中的按钮）、`Button::image(img)`（纯图标）、`Button::image_and_text(img, text)`。

> 按钮上**没有** `text_color`。想改文字颜色，把文字写成 `RichText`（见下面“按钮内含富文本”）。

带图标的按钮：

```rust
ui.add(
    egui::Button::image_and_text(
        egui::include_image!("assets/icon.png"),
        "Save")
);
```

按钮内含富文本：

```rust
ui.add(egui::Button::new(egui::RichText::new("Save").size(16.0).color(egui::Color32::WHITE)));
```

## 5.4 Checkbox（复选框） / RadioButton（单选按钮）

```rust
let mut checked = true;
ui.checkbox(&mut checked, "Enable feature");

#[derive(PartialEq)]
enum Mode { A, B, C }
let mut mode = Mode::A;
ui.horizontal(|ui| {
    ui.radio_value(&mut mode, Mode::A, "A");
    ui.radio_value(&mut mode, Mode::B, "B");
    ui.radio_value(&mut mode, Mode::C, "C");
});
```

![3](./assets/c5/3.png)

`radio_value` 也适用于整数、字符串等任何 `PartialEq` 类型。

同一类的其他控件：

```rust
// 看起来像按钮的开关（绑定 bool）
ui.toggle_value(&mut on, "Toggle");

// 可选中的文字项，常用于列表、标签页
if ui.selectable_label(selected, "Item").clicked() {
    selected = !selected;
}

#[derive(PartialEq)]
enum Tab { Home, Settings }
let mut tab = Tab::Home;
ui.selectable_value(&mut tab, Tab::Home, "Home");
ui.selectable_value(&mut tab, Tab::Settings, "Settings");

// 手动判断选中，自己处理点击
if ui.radio(mode == Mode::A, "A").clicked() {
    mode = Mode::A;
}

// 不确定态（只改外观，点击后仍会切换 bool）和无文字复选框
ui.add(egui::Checkbox::new(&mut checked, "Mixed").indeterminate(true));
ui.add(egui::Checkbox::without_text(&mut checked));
```

## 5.5 Slider（滑块）

```rust
let mut v: f32 = 0.0;
ui.add(egui::Slider::new(&mut v, 0.0..=100.0).text("My value"));
```

builder 常用方法：

```rust
ui.add(
    egui::Slider::new(&mut v, 0.0..=100.0)
        .text("volume")
        .clamping(egui::SliderClamping::Always)  // 拖动时也限制在范围内
        .step_by(1.0)         // 步长
        .fixed_decimals(2)    // 显示几位小数
        .prefix(">")          // 数字前缀
        .suffix("%")          // 数字后缀
        .orientation(egui::SliderOrientation::Vertical) // 垂直滑块
);
```

![4](./assets/c5/4.png)

整数也行：

```rust
ui.add(egui::Slider::new(&mut age, 0..=120).text("age"));
```

更多 builder 方法：

| 方法                                                               | 作用                                                              |
| ------------------------------------------------------------------ | ----------------------------------------------------------------- |
| `.text_color(c)`                                                   | 滑块旁边文字的颜色                                                |
| `.vertical()`                                                      | 垂直滑块，等价于 `.orientation(Vertical)`                         |
| `.logarithmic(true)`                                               | 对数刻度，配合 `.smallest_positive(f64)` / `.largest_finite(f64)` |
| `.handle_shape(HandleShape)`                                       | 手柄形状：`Circle` 或 `Rect { aspect_ratio }`                     |
| `.trailing_fill(bool)`                                             | 手柄左侧填充颜色，默认关                                          |
| `.smart_aim(bool)`                                                 | 拖动时吸附到“整齐的数”，默认开                                    |
| `.show_value(bool)`                                                | 是否显示右边的数值框，默认 `true`                                 |
| `.drag_value_speed(f64)`                                           | 数值框拖动速度                                                    |
| `.min_decimals(n)` / `.max_decimals(n)` / `.max_decimals_opt(opt)` | 小数位范围                                                        |
| `.custom_formatter(f)` / `.custom_parser(f)`                       | 自定义数值 ↔ 文本的转换                                           |
| `.binary(..)` / `.octal(..)` / `.hexadecimal(..)`                  | 按进制显示（整数）                                                |
| `.update_while_editing(bool)`                                      | 键盘输入时是否每次按键都更新值，默认 `true`                       |
| `.integer()`                                                       | 在 `f64` 滑块上选整数（0 位小数，步长 1）                         |
| `Slider::from_get_set(range, f)`                                   | 不直接绑定变量，用 getter/setter                                  |

0.37 还新增了 `RangeSlider`：一根滑轨上两个手柄，用来选一段范围。

```rust
let (mut low, mut high) = (20.0_f32, 80.0_f32);
ui.add(egui::RangeSlider::new(&mut low, &mut high, 0.0..=100.0).text("范围"));
ui.label(format!("{low:.0} ~ {high:.0}"));
```

![5](./assets/c5/5.png)

两个手柄可以贴到一起，但不会交叉——下限永远跑不到上限右边。其他 builder 方法和 `Slider` 一样（`step_by`、`logarithmic`、`vertical`、`integer()` 等）。

## 5.6 DragValue（可拖动的数值）

显示一个数字，鼠标按住可以拖动改值。比 Slider 省地方。

```rust
ui.add(egui::DragValue::new(&mut v).speed(0.1).range(0.0..=100.0).prefix("v="));
```

![6](./assets/c5/6.png)

按住 `Shift` 拖动可以更慢（速度除以 10，更精细）。双击可以输入数字。

更多 builder 方法：

| 方法                                                           | 作用                                               |
| -------------------------------------------------------------- | -------------------------------------------------- |
| `.min_size(Vec2)`                                              | 最小尺寸                                           |
| `.clamp_existing_to_range(bool)`                               | 已有值超出 `range` 时是否也被夹回范围，默认 `true` |
| `.suffix(..)`                                                  | 数字后缀（和 `prefix` 对应）                       |
| `.min_decimals(n)` / `.max_decimals(n)` / `.fixed_decimals(n)` | 小数位控制                                         |
| `.custom_formatter(f)` / `.custom_parser(f)`                   | 自定义数值 ↔ 文本的转换                            |
| `.binary(..)` / `.octal(..)` / `.hexadecimal(..)`              | 按进制显示（整数）                                 |
| `.update_while_editing(bool)`                                  | 键盘输入时是否每次按键都更新值，默认 `true`        |
| `.clip_text(bool)`                                             | 编辑文字时保持控件宽度，文字在里面滚动             |
| `DragValue::from_get_set(f)`                                   | 不直接绑定变量，用 getter/setter                   |

**行为说明**：当 DragValue 获得焦点时（处于文本编辑模式），如果外部代码修改了值，DragValue 不会回滚到之前的值。这意味着你可以在 DragValue 获得焦点时安全地通过其他方式修改值。

## 5.7 TextEdit（文本框）

详见 [第八章](chapter_8.md)。这里只放最常用形式：

```rust
let mut s = String::new();
let mut password = String::new();
ui.text_edit_singleline(&mut s);   // 单行
ui.text_edit_multiline(&mut s);    // 多行
ui.code_editor(&mut s);            // 等宽 + 多行 + Tab 缩进

// 带提示文字 / 密码框
ui.add(
    egui::TextEdit::singleline(&mut password)
        .password(true)
        .hint_text("输入密码")
        .desired_width(200.0)
);
```

![7](./assets/c5/7.png)

## 5.8 Hyperlink（超链接）

```rust
ui.hyperlink("https://github.com/emilk/egui");
ui.hyperlink_to("egui 主页", "https://github.com/emilk/egui");
ui.add(egui::Hyperlink::from_label_and_url("点击这里", "https://example.com").open_in_new_tab(true));
```

点击会在浏览器打开。

如果只想要“看起来像链接”的文字、点击后自己处理，用 `Link`：

```rust
if ui.link("查看文档").clicked() {
    // 自己决定做什么
}
ui.add(egui::Link::new("查看文档"));  // 等价写法
```

## 5.9 Image（图片）

详见 [第九章](chapter_9.md)。最短用法：

```rust
ui.image(egui::include_image!("assets/ferris.png"));
ui.image("https://example.com/foo.png"); // 需要先装 egui_extras 图片加载器
```

`Image` 的常用 builder（完整用法见第九章）：

| 方法                                                                                   | 作用               |
| -------------------------------------------------------------------------------------- | ------------------ |
| `.max_width(f32)` / `.max_height(f32)` / `.max_size(Vec2)`                             | 限制最大尺寸       |
| `.fit_to_exact_size(Vec2)` / `.fit_to_original_size(scale)` / `.fit_to_fraction(Vec2)` | 指定缩放方式       |
| `.shrink_to_fit()`                                                                     | 只缩小不放大       |
| `.maintain_aspect_ratio(bool)`                                                         | 是否保持宽高比     |
| `.tint(c)` / `.bg_fill(c)`                                                             | 着色 / 背景色      |
| `.corner_radius(r)`                                                                    | 圆角               |
| `.rotate(angle, origin)`                                                               | 旋转               |
| `.uv(rect)`                                                                            | 只显示图片的一部分 |
| `.sense(Sense)`                                                                        | 让图片可点击       |
| `.show_loading_spinner(bool)`                                                          | 加载中是否显示转圈 |
| `.alt_text(..)`                                                                        | 无障碍替代文字     |

## 5.10 Separator（分隔线）

```rust
ui.label("上");
ui.separator();
ui.label("下");

ui.add(egui::Separator::default().spacing(12.0).grow(8.0));
```

| 方法                            | 作用                               |
| ------------------------------- | ---------------------------------- |
| `.spacing(f32)`                 | 线两侧留白                         |
| `.grow(f32)` / `.shrink(f32)`   | 把线两端拉长 / 缩短                |
| `.horizontal()` / `.vertical()` | 强制方向（默认按所在布局自动判断） |

## 5.11 ProgressBar（进度条）

```rust
let progress: f32 = 0.42;
ui.add(egui::ProgressBar::new(progress).text("42%"));
ui.add(egui::ProgressBar::new(progress).animate(true)); // 动画
ui.add(egui::ProgressBar::new(progress).show_percentage());
```

| 方法                                           | 作用                                  |
| ---------------------------------------------- | ------------------------------------- |
| `.text(..)` / `.show_percentage()`             | 自定义文字 / 显示百分比               |
| `.fill(Color32)`                               | 进度条填充色                          |
| `.desired_width(f32)` / `.desired_height(f32)` | 尺寸                                  |
| `.corner_radius(r)`                            | 圆角（与 `animate` 同用时动画不显示） |
| `.animate(bool)`                               | 进度未满时的加载动画，会持续重绘      |

## 5.12 Spinner（加载动画）

```rust
if loading {
    ui.spinner();
}

ui.add(egui::Spinner::new().size(32.0).color(egui::Color32::LIGHT_BLUE));
```

## 5.13 ColorPicker（颜色选择器）

```rust
let mut color: egui::Color32 = egui::Color32::RED;
ui.color_edit_button_srgba(&mut color);
// 或者，可以控制透明度选项
egui::color_picker::color_edit_button_srgba(ui, &mut color, egui::color_picker::Alpha::OnlyBlend);
```

`Alpha` 有三个取值：`Opaque`（不显示透明度）、`OnlyBlend`（普通混合）、`BlendOrAdditive`（混合 / 叠加都可选）。

`ui` 上还有 `color_edit_button_hsva` / `color_edit_button_srgb`（`[u8; 3]`）。`egui::color_picker` 模块里另有 `color_edit_button_rgba` / `color_edit_button_rgb`（`[f32; 3]`）、直接内嵌的选择面板 `color_picker_color32` / `color_picker_hsva_2d`，以及只显示一块颜色的 `show_color`。

## 5.14 控件大小

用 `ui.add_sized` 指定大小：

```rust
ui.add_sized([80.0, 24.0], egui::Button::new("Fixed"));
```

也可以用 `ui.spacing_mut()` 调整后续所有控件的默认间距/高度：

```rust
ui.spacing_mut().button_padding = egui::vec2(16.0, 4.0);
ui.spacing_mut().interact_size = egui::vec2(80.0, 24.0);
```

## 5.15 提示文字（tooltip）

任何 `Response` 都能加 tooltip：

```rust
ui.button("Save").on_hover_text("保存到磁盘");
ui.button("X").on_hover_ui(|ui| {
    ui.label("详细说明");
    ui.label("可以放任意 UI");
});
```

## 5.16 其他便捷控件

`Ui` 上还有一批不单独成节的小工具：

```rust
ui.colored_label(egui::Color32::RED, "错误");    // 带颜色的文字
ui.heading("标题");                              // 标题样式
ui.monospace("mono");                            // 等宽
ui.code("let x = 1;");                           // 等宽 + 背景
ui.small("小字");
ui.strong("更亮");
ui.weak("更淡");
ui.small_button("x");                            // 小按钮

ui.drag_angle(&mut radians);                     // 传入弧度，界面显示为度
ui.drag_angle_tau(&mut radians);                 // 传入弧度，界面显示为圈数

egui::reset_button(ui, &mut value, "重置");     // 值与 Default 不同时才可点
egui::global_theme_preference_buttons(ui);       // 浅色 / 深色 / 跟随系统 三个按钮

```

限制交互也一样简单：

```rust
ui.add_enabled(false, egui::Button::new("不可用")); // 灰掉且不响应
ui.add_visible(false, egui::Label::new("不显示")); // 占位但不画
```

## 5.17 控件去哪查

- 文档：<https://docs.rs/egui>
- 源码：`crates/egui/src/widgets/mod.rs` 是入口，每个控件一个文件（`button.rs`、`slider.rs` 等）。
- 演示：跑 `cargo run -p egui_demo_app`，里面“Widget Gallery”一节基本所有控件都有。

# 第七章 容器：面板、窗口与滚动区

egui 的“容器”在 `crates/egui/src/containers/` 下，是用来组织更大块界面的：面板（`Panel`）、窗口（`Window`）、滚动区（`ScrollArea`）、折叠头（`CollapsingHeader`）、框架（`Frame`）、菜单（`MenuBar`）、弹出层（`Popup`/`Area`）等。

> 0.37 里没有 `SidePanel` 和 `TopBottomPanel` 了，四个方向的面板统一成一个 `egui::Panel`（`Panel::left/right/top/bottom`）。

## 7.1 CentralPanel：中央面板

最常用的顶层容器，占满剩余空间。

```rust
egui::CentralPanel::default().show(ui, |ui| {
    ui.label("主内容");
});
```

> ⚠ 顶层面板中，`CentralPanel` **必须最后加**。它吃掉所有剩余空间。

`App::ui` 拿到的根 `Ui` 没有边距也没有背景，所以通常要套一层 `CentralPanel`。几个构造函数：

| 写法                              | 效果                                              |
| --------------------------------- | ------------------------------------------------- |
| `CentralPanel::default()`         | 有背景色和 8 像素内边距（`Frame::central_panel`） |
| `CentralPanel::default_margins()` | 同上，名字更直白                                  |
| `CentralPanel::no_frame()`        | 无边距无背景（等价于 `.frame(Frame::NONE)`）      |
| `.frame(frame)`                   | 自定义 `Frame`                                    |

## 7.2 Panel（左/右）：侧边面板

```rust
egui::Panel::left("left_panel").show(ui, |ui| {
    ui.heading("左侧");
    let _ = ui.button("点我");
});

egui::Panel::right("right_panel")
    .resizable(true)
    .default_size(200.0)
    .size_range(150.0..=400.0)
    .show(ui, |ui| {
        ui.label("右侧");
    });

egui::CentralPanel::default().show(ui, |ui| {
    ui.label("中间");
});
```

要点：

- `Panel::left("id")` / `right("id")` / `top("id")` / `bottom("id")`。
- 第一个参数是 id 盐（`impl AsIdSalt`），用来记住用户拖动后的尺寸，同一个父 `Ui` 里不能重名。直接传 `&str` 就行。
- 左右面板的“尺寸”指宽度，上下面板指高度，所以 builder 方法不分 `width`/`height`，统一叫 `*_size`。
- **添加顺序很重要**：先加的面板在外层，最后加的在最里。`CentralPanel` 永远最后。
- 面板尺寸都包含边距和描边（outer size）。

常用 builder：

| 方法                                | 作用                             | 默认值                    |
| ----------------------------------- | -------------------------------- | ------------------------- |
| `.resizable(bool)`                  | 能否拖动边缘调整尺寸             | 左右 `true`，上下 `false` |
| `.default_size(f32)`                | 初始尺寸                         | 左右 200，上下按内容      |
| `.min_size(f32)` / `.max_size(f32)` | 最小 / 最大尺寸                  | 左右最小 96，上下最小 20  |
| `.size_range(range)`                | 一次设范围，如 `150.0..=400.0`   | —                         |
| `.exact_size(f32)`                  | 固定尺寸                         | —                         |
| `.frame(Frame)`                     | 自定义背景、边距                 | `Frame::side_top_panel`   |
| `.show_separator_line(bool)`        | 与内部区域之间是否画分隔线       | `true`                    |
| `.drag_to_open(bool)`               | 折叠后是否留拖拽手柄用来重新打开 | `true`                    |

> 想让可拖动的面板真的能变宽，里面的内容得“吃满”可用空间（用 `ScrollArea`、`TextEdit`、`Separator`、`ui.take_available_space()` 等），否则面板会缩回内容大小。

### 可折叠面板

```rust
let mut expanded = true; // 通常放在你的 App 结构体里
egui::Panel::left("side").show_collapsible(ui, &mut expanded, |ui| {
    ui.label("可折叠侧栏");
});
ui.toggle_value(&mut expanded, "侧栏");
```

- `show_collapsible(ui, &mut bool, ..)` 带滑动动画，返回 `Option<InnerResponse<R>>`（完全收起时是 `None`）。
- 用户把面板拖到小于 `min_size`，或双击边缘，会自己把 `expanded` 改成 `false`。所以参数是 `&mut bool`。
- 完全收起后边缘会留一个细小的拖拽手柄，鼠标悬停时可见；往外拖过 `min_size`（或双击）重新打开。用 `.drag_to_open(false)` 关掉。
- `Panel::show_switched(ui, &mut expanded, collapsed_panel, expanded_panel, |ui, expanded| ..)` 用于“窄栏 ⇄ 宽栏”切换，两个面板必须用不同的 id。

> 旧名字 `show_inside`、`show_animated_inside`、`show_animated_between_inside` 已弃用，分别改成 `show`、`show_collapsible`、`show_switched`。

## 7.3 Panel（上/下）：顶栏与底栏

```rust
egui::Panel::top("menu_bar").show(ui, |ui| {
    egui::MenuBar::new().ui(ui, |ui| {
        ui.menu_button("文件", |ui| {
            if ui.button("新建").clicked() { /* ... */ }
            if ui.button("退出").clicked() { /* ... */ }
        });
        ui.menu_button("帮助", |ui| {
            if ui.button("关于").clicked() { /* ... */ }
        });
    });
});

egui::Panel::bottom("status_bar").show(ui, |ui| {
    ui.label("就绪");
});

egui::CentralPanel::default().show(ui, |ui| {
    ui.label("主体");
});
```

典型用法：顶上放菜单栏或工具栏，底下放状态栏。上下面板默认**不可**拖动（`resizable(false)`），需要的话自己 `.resizable(true)`。

## 7.4 Window：浮动窗口

```rust
let ctx = ui.ctx().clone(); // 在 App::ui 里拿 Context

egui::Window::new("设置")
    .open(&mut show_window)   // 是否显示，关闭按钮会把这里设成 false
    .resizable(true)
    .collapsible(true)
    .default_pos([100.0, 100.0])
    .default_size([300.0, 200.0])
    .min_width(200.0)
    .vscroll(true)             // 内置垂直滚动
    .hscroll(false)
    .show(&ctx, |ui| {
        ui.label("窗口内容");
    });
```

> 注意 `Window::show` 第一个参数是 `&Context`，不是 `ui`——因为窗口是顶层的，直接挂在 ctx 上。在 `App::ui` 里用 `ui.ctx()` 取。窗口要在所有顶层面板之后添加。

`Window::new(title)` 的 title 同时是 ID 来源，必须唯一且不能变；标题会变或有同名窗口时，用 `.id(...)`。

`Window` builder 还有：

| 方法                                                    | 作用                                         |
| ------------------------------------------------------- | -------------------------------------------- |
| `.title_bar(bool)`                                      | 要不要标题栏                                 |
| `.drag_area(WindowDrag)`                                | 从哪里拖动，见下                             |
| `.movable(bool)`                                        | 能否移动（`false` 时强制 `WindowDrag::Off`） |
| `.frame(Frame)` / `.title_frame(Frame)`                 | 内容区 / 标题栏边框（分开设置）              |
| `.default_pos(p)` / `.current_pos(p)` / `.fixed_pos(p)` | 初始位置 / 本帧强制位置 / 固定位置           |
| `.anchor(Align2, offset)`                               | 贴靠屏幕某个角，如 `Align2::RIGHT_TOP`       |
| `.default_size(s)` / `.fixed_size(s)` / `.auto_sized()` | 初始 / 固定 / 自适应内容的尺寸               |
| `.min_size(s)` / `.max_size(s)` / `.min_width(w)` 等    | 尺寸限制                                     |
| `.default_open(bool)`                                   | 折叠状态的初始值                             |
| `.constrain(bool)`                                      | 是否限制在屏幕内（默认 `true`）              |
| `.order(Order::Foreground)`                             | 层级                                         |
| `.id(Id::unique(...))`                                  | 手动指定 ID（同名多窗口必须）                |

`WindowDrag` 的四个变体：

| 变体              | 含义                                               |
| ----------------- | -------------------------------------------------- |
| `OnTouch`（默认） | 检测到触摸屏时等同 `Anywhere`，否则等同 `TitleBar` |
| `TitleBar`        | 只能从标题栏拖                                     |
| `Anywhere`        | 窗口任意位置都能拖                                 |
| `Off`             | 不能拖                                             |

注意：**egui 的 Window 不是操作系统窗口**，是 egui 自己画的浮动层。要开原生 OS 窗口用 viewport（见后）。

## 7.5 ScrollArea：滚动区

```rust
egui::ScrollArea::vertical().show(ui, |ui| {
    for i in 0..1000 {
        ui.label(format!("行 {i}"));
    }
});
```

要点：

- `ScrollArea::vertical()` / `horizontal()` / `both()`（还有 `neither()` 和 `new([bool; 2])`）。
- 闭包里的 `ui` 是滚动区内部的 UI。
- ⚠ `show` **会把所有内容都布局一遍**，只是用剪裁省掉看不见部分的绘制。内容很多（上万行）时，改用 `show_rows` 或 `show_viewport`。

### 只排可见的行

```rust
let row_height = ui.text_style_height(&egui::TextStyle::Body);
egui::ScrollArea::vertical().show_rows(ui, row_height, 100_000, |ui, row_range| {
    for row in row_range {
        ui.label(format!("行 {row}"));
    }
});
```

`show_rows(ui, 行高, 总行数, |ui, 可见行范围| ..)` 只需要给出可见的那几行。行高不含间距；放按钮时用 `ui.spacing().interact_size.y`。更自由的版本是 `show_viewport(ui, |ui, viewport: Rect| ..)`，闭包拿到当前可见区域，自己决定画什么。

### 常用 builder

```rust
egui::ScrollArea::vertical()
    .auto_shrink([false; 2])      // 不自动收缩
    .stick_to_bottom(true)        // 内容增长时保持贴底（日志、聊天窗口）
    .scroll_bar_visibility(egui::scroll_area::ScrollBarVisibility::AlwaysVisible)
    .max_height(400.0)
    .id_salt("log")               // 同一个 Ui 里有多个滚动区时区分
    .show(ui, |ui| { /* ... */ });
```

| 方法                                               | 作用                                                   | 默认值                     |
| -------------------------------------------------- | ------------------------------------------------------ | -------------------------- |
| `.auto_shrink([bool; 2])`                          | 内容少时是否缩小外框                                   | `[true; 2]`                |
| `.stick_to_bottom(bool)` / `.stick_to_right(bool)` | 内容增长时保持贴底 / 贴右，用户手动滚开后解除          | `false`                    |
| `.max_width(w)` / `.max_height(h)`                 | 外框最大尺寸                                           | 无限                       |
| `.scroll_bar_visibility(v)`                        | `AlwaysHidden` / `VisibleWhenNeeded` / `AlwaysVisible` | `VisibleWhenNeeded`        |
| `.scroll_source(ScrollSource)`                     | 允许哪些方式滚动（滚动条、拖拽内容、鼠标滚轮）         | 滚动条和滚轮开，拖拽仅触屏 |
| `.wheel_scroll_multiplier(vec2)`                   | 滚轮速度倍率                                           | `(1, 1)`                   |
| `.animated(bool)`                                  | `scroll_to_*` 是否带动画                               | `true`                     |
| `.content_margin(m)`                               | 内容周围的额外边距                                     | 取自 `Style`               |

`ScrollArea::show` 返回 `ScrollAreaOutput<R>`，字段有 `inner`（闭包返回值）、`id`、`state`、`content_size`、`inner_rect`。`state.clamped_offset()` 能读到当前滚动偏移。

### 程序化滚动

设初始/强制偏移，用 builder：

```rust
egui::ScrollArea::vertical()
    .vertical_scroll_offset(0.0)   // 本帧强制滚到顶
    .show(ui, |ui| { /* ... */ });
// 还有 .horizontal_scroll_offset(f32) 和 .scroll_offset(Vec2)
```

滚到某个控件或位置，用 `Response::scroll_to_me` 或 `Ui` 上的方法：

```rust
let r = ui.label("看我");
r.scroll_to_me(Some(egui::Align::Center));

ui.scroll_to_cursor(Some(egui::Align::BOTTOM)); // 滚到当前光标处
ui.scroll_to_rect(r.rect, None);                // 滚到某个矩形
ui.scroll_with_delta(egui::vec2(0.0, -50.0));   // 相对滚动
```

这些调用作用于它们所在的 `ScrollArea`。

> 滚动状态（`scroll_area::State`）的 `offset` 字段是私有的，不能再像旧版本那样 `state.offset.y = 0.0` 直接改；用上面的 builder 或 `scroll_to_*`。

## 7.6 CollapsingHeader：折叠头

```rust
ui.collapsing("高级选项", |ui| {
    ui.label("这里是被折叠的内容");
    ui.checkbox(&mut opt1, "选项 1");
});
```

`ui.collapsing` 就是 `CollapsingHeader::new(..).show(ui, ..)` 的简写，默认折叠。builder 版本：

```rust
egui::CollapsingHeader::new("标题")
    .default_open(true)
    .show(ui, |ui| { /* ... */ });
```

| 方法                       | 作用                                                            |
| -------------------------- | --------------------------------------------------------------- |
| `.default_open(bool)`      | 初始是否展开（默认折叠）                                        |
| `.open(Option<bool>)`      | `Some(true)` / `Some(false)` 本帧强制展开 / 收起，`None` 不干预 |
| `.id_salt(..)`             | 标题会变或重名时手动指定 ID                                     |
| `.enabled(bool)`           | `false` 时变灰、不可点                                          |
| `.show_background(bool)`   | 标题后面画背景（默认 `false`）                                  |
| `.icon(fn)`                | 换掉小三角图标                                                  |
| `.show_unindented(ui, ..)` | 内容不缩进                                                      |

`show` 返回 `CollapsingResponse<R>`，有 `header_response`、`body_response`、`body_returned`（折叠时为 `None`）、`openness`（0~1）。

> 折叠状态是 egui 按 ID 存的，没有“传入 `&mut bool`”的接口。想从外部控制，用 `.open(Some(..))`，或者用 `egui::collapsing_header::CollapsingState` 自己画标题：
>
> ```rust
> let id = ui.make_persistent_id("my_header");
> egui::collapsing_header::CollapsingState::load_with_default_open(ui.ctx(), id, false)
>     .show_header(ui, |ui| {
>         ui.label("自定义标题");
>     })
>     .body(|ui| {
>         ui.label("内容");
>     });
> ```

## 7.7 Frame：装饰框

`Frame` 给内容加背景、边框、圆角、内边距。

```rust
egui::Frame::group(ui.style())
    .stroke(egui::Stroke::new(1.0, egui::Color32::GRAY))
    .fill(egui::Color32::from_gray(30))
    .inner_margin(8.0)
    .corner_radius(6)
    .show(ui, |ui| {
        ui.label("被框起来的内容");
    });
```

`Frame` 的字段（也都有同名 builder 方法）：

| 字段            | 含义                                                                          |
| --------------- | ----------------------------------------------------------------------------- |
| `inner_margin`  | 内边距（CSS 的 padding）                                                      |
| `fill`          | 背景色                                                                        |
| `stroke`        | 边框                                                                          |
| `corner_radius` | 圆角，类型 `CornerRadius`（0.36 之前叫 `Rounding`），`.corner_radius(6)` 即可 |
| `outer_margin`  | 外边距                                                                        |
| `shadow`        | 阴影                                                                          |

预设的 Frame：

| 预设                                                                  | 用途                                                                             |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `Frame::group(style)`                                                 | 组框：6 像素内边距 + 细边框                                                      |
| `Frame::side_top_panel(style)`                                        | 所有 `Panel`（左右上下）默认用的框                                               |
| `Frame::central_panel(style)`                                         | `CentralPanel` 默认框                                                            |
| `Frame::window(style)` / `Frame::menu(style)` / `Frame::popup(style)` | 窗口 / 菜单 / 弹出层                                                             |
| `Frame::canvas(style)` / `Frame::dark_canvas(style)`                  | 画图用的画布底                                                                   |
| `Frame::NONE`                                                         | 无装饰（是常量，不是 0.36 时代的 `Frame::none()` 函数；`Frame::new()` 与它等价） |

> 没有 `Frame::side_bottom_panel`：上下左右面板共用 `Frame::side_top_panel`。

`CentralPanel`、`Panel` 等也接受自定义 frame：

```rust
egui::CentralPanel::default().frame(egui::Frame::NONE).show(ui, |ui| {
    // 无背景无边框
});
```

## 7.8 Area：浮动层（底层）

`Area` 是更底层的“任意位置浮层”，`Window` 就是基于它做的。

```rust
egui::Area::new(egui::Id::unique("my_area"))
    .fixed_pos(egui::pos2(100.0, 100.0))
    .order(egui::Order::Foreground)
    .show(&ctx, |ui| {
        ui.label("飘在任意位置");
    });
```

写自定义弹出菜单、提示框时常用。`Area::new` 的参数是完整的 `Id`，要自己保证全局唯一。

## 7.9 Popup：弹出层

`Popup` 是 `Area` 之上的封装，配合 `ComboBox`、菜单等用。0.36 时代的 `egui::popup::popup_above_or_below_widget` 和 `egui::AboveOrBelow` 已经删了，统一用它。最常见的写法：点按钮开关一个弹窗。

```rust
let button = ui.button("下拉");
egui::Popup::from_toggle_button_response(&button).show(|ui| {
    ui.set_min_width(120.0);
    let _ = ui.button("选项 A");
    let _ = ui.button("选项 B");
});
```

`Popup` 的几个入口：

| 入口                                        | 行为                                                                           |
| ------------------------------------------- | ------------------------------------------------------------------------------ |
| `Popup::from_response(&resp)`               | 相对控件显示，**默认一直打开**，开关自己用 `.open(..)` / `.open_bool(..)` 控制 |
| `Popup::from_toggle_button_response(&resp)` | 点击控件切换开关，状态存在 `Memory` 里                                         |
| `Popup::menu(&resp)`                        | 点击打开的菜单样式（竖排、无间距）                                             |
| `Popup::context_menu(&resp)`                | 右键打开，出现在鼠标位置                                                       |

自己管开关状态时：

```rust
let mut open = false; // 通常放在 App 结构体里
let button = ui.button("下拉");
if button.clicked() {
    open = !open;
}

egui::Popup::from_response(&button)
    .open_bool(&mut open)                          // 开关状态
    .align(egui::RectAlign::BOTTOM_START)          // 相对控件的位置
    .close_behavior(egui::PopupCloseBehavior::CloseOnClickOutside)
    .show(|ui| {
        let _ = ui.button("选项 A");
    });
```

常用 builder：

| 方法                                  | 作用                                                                                                                  |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `.open(bool)`                         | 强制打开或关闭                                                                                                        |
| `.open_bool(&mut bool)`               | 用一个 bool 存开关，关闭时会被写成 `false`                                                                            |
| `.align(RectAlign)`                   | 默认位置，如 `BOTTOM_START`（默认）、`TOP_END`、`RIGHT_START`；放不下时自动换到备选位置，见 `.align_alternatives(..)` |
| `.close_behavior(..)`                 | `CloseOnClick`（默认，点哪都关）、`CloseOnClickOutside`、`IgnoreClicks`                                               |
| `.gap(f32)` / `.width(f32)`           | 与控件的间隔 / 宽度                                                                                                   |
| `.at_pointer()` / `.at_position(pos)` | 改成相对鼠标 / 固定坐标                                                                                               |

`show` 返回 `Option<InnerResponse<R>>`，弹窗没打开时是 `None`。

更常用的右键菜单：

```rust
let r = ui.label("右键我");
r.context_menu(|ui| {
    if ui.button("复制").clicked() { /* ... */ }
    if ui.button("粘贴").clicked() { /* ... */ }
});
```

## 7.10 ComboBox：下拉框

```rust
let mut choice = 0;
egui::ComboBox::from_label("选择")
    .selected_text(format!("选项 {}", choice))
    .show_ui(ui, |ui| {
        ui.selectable_value(&mut choice, 0, "选项 0");
        ui.selectable_value(&mut choice, 1, "选项 1");
        ui.selectable_value(&mut choice, 2, "选项 2");
    });
```

`selectable_value` 也支持任何 `PartialEq` 类型（枚举、字符串等）。

选项是“下标 → 文字”这种结构时，有现成的 `show_index`：

```rust
let names = ["小", "中", "大"];
let mut idx = 0usize;
egui::ComboBox::from_label("尺寸").show_index(ui, &mut idx, names.len(), |i| names[i]);
```

构造与常用 builder：

| 写法                           | 作用                            |
| ------------------------------ | ------------------------------- |
| `ComboBox::from_label("标签")` | 标签文字同时当 ID，放在框的右边 |
| `ComboBox::from_id_salt("id")` | 没有标签，只给 ID               |
| `ComboBox::new("id", "标签")`  | 两者都给（ID 在前）             |
| `.selected_text(..)`           | 折叠时显示的文字                |
| `.width(f32)` / `.height(f32)` | 框宽 / 下拉列表最大高度         |
| `.close_behavior(..)`          | 选中后是否关闭，见 7.9          |

`show_ui` 返回 `InnerResponse<Option<R>>`，下拉列表没展开时 `inner` 是 `None`。

## 7.11 Menu：菜单栏

```rust
egui::MenuBar::new().ui(ui, |ui| {
    ui.menu_button("文件", |ui| {
        if ui.button("新建").clicked() {}
        if ui.button("打开").clicked() {}
        ui.separator();
        ui.menu_button("最近", |ui| {          // 菜单里再套 menu_button 就是子菜单
            if ui.button("a.txt").clicked() {
                ui.close();                      // 主动关掉菜单
            }
        });
        if ui.button("退出").clicked() {
            ui.close();
        }
    });
    ui.menu_button("编辑", |ui| {
        if ui.button("撤销").clicked() {}
    });
});
```

- `MenuBar::new().ui(ui, ..)` 取代了旧的 `egui::menu::bar(..)`。
- 在菜单里点普通按钮默认会自动关闭菜单；`ui.close()` 用于需要手动关闭的场合。
- `ui.menu_button(..)` 在菜单外是顶层菜单按钮，在菜单内自动变成子菜单。

## 7.12 Modal：模态框

`Modal`（`containers/modal.rs`）会盖住整个界面，阻止点击穿透：

```rust
let mut show_modal = true; // 通常放在 App 结构体里
if show_modal {
    let modal = egui::Modal::new(egui::Id::unique("my_modal")).show(&ctx, |ui| {
        ui.heading("确认删除？");
        ui.horizontal(|ui| {
            if ui.button("确定").clicked() {
                ui.close();
            }
            if ui.button("取消").clicked() {
                ui.close();
            }
        });
    });
    if modal.should_close() {
        show_modal = false;
    }
}
```

`ModalResponse::should_close()` 在以下情况为 `true`：点了背景遮罩、内部调用了 `ui.close()`、或这是最上层的模态框且按下了 Esc。另外可以用 `.backdrop_color(..)`、`.frame(..)` 改外观。

## 7.13 Aligned：把内容对齐到角落

0.37 新增的容器。把里面测出来的内容摆到父 `Ui` 可用空间的某个位置（右下角、居中、左上……），不用自己算坐标。

```rust
egui::Aligned::new(egui::Align2::RIGHT_BOTTOM).show(ui, |ui| {
    ui.label("右下角");
    let _ = ui.button("点我");
});
```

要点：

- 第一个参数是 `Align2`（`LEFT_TOP`、`CENTER_CENTER`、`RIGHT_BOTTOM` 等）。
- 即时模式下它只能拿到**上一帧**测出的尺寸来定位，所以第一帧内容不显示，并且会自己 `ctx.request_discard` 再跑一遍。也就是说不会闪，但意味着首帧拿不到它的尺寸。
- 和面板一样，它在父 `Ui` 的主轴方向占位。对齐到末端时，后面加的控件会排在它前面。
- 同一个 `Ui` 里放多个 `Aligned` 要加 `.id_salt("...")` 区分。

## 7.14 Sides：两端对齐

左边一组控件、右边一组控件，中间自动撑开空白。常用于标题栏、工具栏。

```rust
egui::Sides::new().show(
    ui,
    |ui| {
        ui.heading("标题");
    },
    |ui| {
        if ui.button("关闭").clicked() {}
        if ui.button("设置").clicked() {}
    },
);
```

要点：

- 两个闭包，第一个是左侧（从左往右排），第二个是右侧（**从右往左排**，所以“关闭”在最右）。
- 返回值是 `(左闭包返回值, 右闭包返回值)`，不是 `Response`。
- 空间不够时的处理方式：`.extend()`（默认，撑开父 `Ui`）、`.shrink_left()`、`.shrink_right()`（缩短一侧）；配合 `.truncate()` / `.wrap()` 决定文字截断还是换行。
- `.height(f32)` 设最小高度（默认 `interact_size.y`），`.spacing(f32)` 设两侧最小间距。

## 7.15 容器小结

| 容器               | 用途                                                      |
| ------------------ | --------------------------------------------------------- |
| `CentralPanel`     | 主区域，必须最后加                                        |
| `Panel`            | 左/右/上/下面板（取代旧的 `SidePanel`、`TopBottomPanel`） |
| `Window`           | 浮动窗口（egui 内部，非 OS）                              |
| `ScrollArea`       | 滚动区                                                    |
| `CollapsingHeader` | 折叠                                                      |
| `Frame`            | 装饰框                                                    |
| `Area`             | 任意位置浮层                                              |
| `Popup`            | 弹出层                                                    |
| `ComboBox`         | 下拉框                                                    |
| `MenuBar`          | 菜单栏                                                    |
| `Modal`            | 模态框                                                    |
| `Sides`            | 两端对齐                                                  |
| `Aligned`          | 对齐到角落/边缘（0.37 新增）                              |

写 egui 界面基本就是“把这些容器一层层嵌套，最里面放控件”。

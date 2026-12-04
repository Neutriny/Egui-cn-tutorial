# 第十一章 自定义控件

egui 写自定义控件非常简单——只要实现 `Widget` trait 就行。本章用官方的 toggle switch 示例（`crates/egui_demo_lib/src/demo/toggle_switch.rs`）讲解套路。

## 11.1 Widget trait

```rust
pub trait Widget {
    /// 分配空间、处理交互、绘制、返回 Response
    fn ui(self, ui: &mut Ui) -> Response;
}
```

注意 `self` 是按值消费的——控件是 builder，不是持久的对象。

任何 `FnOnce(&mut Ui) -> Response` 也自动实现 `Widget`，所以你也可以用闭包当控件：

```rust
ui.add(move |ui: &mut egui::Ui| -> egui::Response {
    ui.label("自定义控件") // 闭包的返回值必须是 Response
});
```

也可以给自己的结构体实现 `Widget`（常见写法是让它持有 `&mut` 引用，调用时 `ui.add(Swatch { color: &mut c })`）：

```rust
struct Swatch<'a> {
    color: &'a mut egui::Color32,
}

impl egui::Widget for Swatch<'_> {
    fn ui(self, ui: &mut egui::Ui) -> egui::Response {
        let (rect, mut response) =
            ui.allocate_exact_size(egui::vec2(24.0, 24.0), egui::Sense::click());
        if response.clicked() {
            *self.color = egui::Color32::RED;
            response.mark_changed();
        }
        ui.painter().rect_filled(rect, 4, *self.color);
        response
    }
}
```

## 11.2 写控件的四步

官方推荐的四步：

1. **决定大小**：算出控件想要多大。
2. **分配空间**：`ui.allocate_exact_size(size, sense)` 拿到 `Rect` 和 `Response`。
3. **处理交互**：根据 `Response` 改状态。
4. **绘制**：用 `ui.painter()` 画。

最后把 `Response` 返回给调用者。

分配空间的几个入口：

| 方法                                  | 返回                  | 用途                                   |
| ------------------------------------- | --------------------- | -------------------------------------- |
| `ui.allocate_exact_size(size, sense)` | `(Rect, Response)`    | 最常用：要矩形来画，也要响应           |
| `ui.allocate_response(size, sense)`   | `Response`            | 只要响应，矩形从 `response.rect` 取    |
| `ui.allocate_painter(size, sense)`    | `(Response, Painter)` | 直接给你一个已剪裁到该区域的 `Painter` |
| `ui.allocate_space(size)`             | `(Id, Rect)`          | 只占位，不做交互                       |
| `ui.interact(rect, id, sense)`        | `Response`            | 对已有矩形补做交互检测                 |

## 11.3 完整示例：iOS 风格开关

下面是 egui 官方示例的简化版：

```rust
use egui::*;

pub fn toggle_ui(ui: &mut Ui, on: &mut bool) -> Response {
    // 1. 决定大小：标准按钮高 × 2:1
    let desired_size = ui.spacing().interact_size.y * vec2(2.0, 1.0);

    // 2. 分配空间，声明感知点击
    let (rect, mut response) = ui.allocate_exact_size(desired_size, Sense::click());

    // 3. 处理交互
    if response.clicked() {
        *on = !*on;
        response.mark_changed();  // 告诉调用者我变了
    }

    // 无障碍信息（要在交互和 mark_changed 之后调用；0.37 起用 `Role` 代替旧的 `WidgetType`）
    response.widget_info(|| {
        WidgetInfo::selected(Role::CheckBox, ui.is_enabled(), *on, "")
    });

    // 4. 绘制（只在可见时画）
    if ui.is_rect_visible(rect) {
        // 动画：开关滑动的过渡
        let how_on = ui.ctx().animate_bool_responsive(response.id, *on);
        // 拿当前状态下的颜色
        let visuals = ui.style().interact_selectable(&response, *on);
        let rect = rect.expand(visuals.expansion);
        let radius = 0.5 * rect.height();

        // 画背景胶囊（圆角取半高；0.37 的圆角类型是 CornerRadius，装 u8，
        // 所以 `.rect(..)` 的圆角参数可以直接传 f32/u8，也可以写 CornerRadius::same(..)）
        ui.painter().rect(
            rect,
            CornerRadius::same(radius as u8),
            visuals.bg_fill,
            visuals.bg_stroke,
            StrokeKind::Inside,
        );

        // 画圆点（带动画）
        let circle_x = lerp((rect.left() + radius)..=(rect.right() - radius), how_on);
        let center = pos2(circle_x, rect.center().y);
        ui.painter()
            .circle(center, 0.75 * radius, visuals.bg_fill, visuals.fg_stroke);
    }

    response
}

/// 包装成 Widget，使用更顺手：`ui.add(toggle(&mut my_bool))`
pub fn toggle(on: &mut bool) -> impl egui::Widget + '_ {
    move |ui: &mut egui::Ui| toggle_ui(ui, on)
}
```

使用：

```rust
let mut enabled = true;
ui.add(toggle(&mut enabled));
```

## 11.4 关键 API 解析

### `ui.allocate_exact_size(size, sense) -> (Rect, Response)`

在当前 `Ui` 里申请一块固定大小的空间，返回这块的矩形（屏幕绝对坐标）和交互响应。

`Sense::click()` 表示这块区域感知点击。其它选项见 [第四章](chapter_4.md#45-sense控件感知什么交互)。

### `ui.allocate_ui(size, |ui| ...) -> InnerResponse<R>`

更高级：分配空间的同时在里面给你一个**子 `Ui`**，可以在里面继续放控件。常用于“复合控件”。

```rust
let mut x = 0.0_f32;
let response = ui.allocate_ui(egui::vec2(200.0, 40.0), |ui| {
    ui.horizontal(|ui| {
        ui.label("x:");
        ui.add(egui::DragValue::new(&mut x));
    });
}).response;
```

如果内容超出了你给的尺寸，会自动多占空间；用得比给的少，则只占实际用掉的那部分。

### `ui.painter()`

返回 `&Painter`，可以画各种东西：

```rust
ui.painter().rect(rect, corner_radius, fill, stroke, StrokeKind::Inside);
ui.painter().circle(center, radius, fill, stroke);
ui.painter().line_segment([a, b], stroke);
ui.painter().text(pos, Align2::LEFT_TOP, "hello", FontId::proportional(14.0), color);
ui.painter().rect_filled(rect, corner_radius, fill);
ui.painter().rect_stroke(rect, corner_radius, stroke, StrokeKind::Middle);
ui.painter().circle_filled(center, radius, fill);
```

- `corner_radius` 是 `impl Into<CornerRadius>`，可以直接传整数 / `f32`（如 `4`），或 `CornerRadius::same(4)`。0.36 之前的 `Rounding` 已改名。
- `rect` 和 `rect_stroke` 要多传一个 `StrokeKind`（`Inside` / `Middle` / `Outside`），决定描边画在矩形内侧、居中还是外侧。
- `text` 的 `anchor` 是 `Align2`，表示 `pos` 对应文字框的哪个角；返回文字占的 `Rect`。

坐标系是**屏幕绝对坐标**，不是相对当前 `Ui`。`rect` 给的就是绝对坐标，直接用即可。

### `ui.is_rect_visible(rect)`

剪裁优化。如果这块矩形不在可见区（比如被 `ScrollArea` 滚出去了），就不用画了。`ScrollArea` 里这个检查很重要——能省很多绘制（但布局还是会算，见 7.5）。

### `response.mark_changed()`

告诉调用者“这个控件的值变了”。调用者可以用 `response.changed()` 检测。

### `ui.ctx().animate_bool_responsive(id, bool) -> f32`

egui 的动画 API。给定一个 bool 和 id，返回 0~1 之间的平滑过渡值。bool 变化时返回值会插值过去。非常适合做开关、悬停高亮等过渡。

| 方法                                      | 区别                                       |
| ----------------------------------------- | ------------------------------------------ |
| `animate_bool(id, b)`                     | 线性插值，时长取自 `Style::animation_time` |
| `animate_bool_responsive(id, b)`          | 先快后慢（`cubic_out`），手感更跟手        |
| `animate_bool_with_time(id, b, secs)`     | 自定义时长                                 |
| `animate_bool_with_easing(id, b, easing)` | 自定义缓动函数                             |
| `animate_value_with_time(id, f32, secs)`  | 对任意 `f32` 做插值                        |

### `response.widget_info(|| WidgetInfo::...)`

给屏幕阅读器提供信息。`WidgetInfo` 上没有 `button(...)` / `label(...)` 这种便捷构造了，改用第一个参数（`egui::Role`，直接来自 AccessKit）表明我是谁：

| 你想要的效果 | 写法                                                       |
| ------------ | ---------------------------------------------------------- |
| 普通控件     | `WidgetInfo::new(Role::Button)`                            |
| 带文字的控件 | `WidgetInfo::labeled(Role::Button, enabled, "打开")`       |
| 开关类控件   | `WidgetInfo::selected(Role::CheckBox, enabled, is_on, "")` |
| 数值拖动     | `WidgetInfo::drag_value(enabled, value as f64)`            |
| 滑杆         | `WidgetInfo::slider(enabled, value as f64, "音量")`        |

常用 `Role`：`Button`、`CheckBox`、`RadioButton`、`Label`、`Slider`、`TextInput`（注意是大写的 `CheckBox`，不是 `Checkbox`）。可访问性是可选的，但加上是好习惯。

## 11.5 复合控件（多个简单控件组合）

不需要画图，把现有控件组合起来就行：

```rust
pub fn slider_vec2(value: &mut egui::Vec2) -> impl egui::Widget + '_ {
    move |ui: &mut egui::Ui| {
        ui.horizontal(|ui| {
            ui.add(egui::Slider::new(&mut value.x, 0.0..=1.0).text("x"));
            ui.add(egui::Slider::new(&mut value.y, 0.0..=1.0).text("y"));
        })
        .response
    }
}

// 用
let mut v = egui::Vec2::new(0.5, 0.5);
ui.add(slider_vec2(&mut v));
```

注意返回的是 `.response`（外层 horizontal 容器的 Response），不是 `inner`。

## 11.6 带状态的控件

如果控件需要跨帧记住状态（比如光标位置、滚动），把它存在 `egui::Memory` 的 `data`（`IdTypeMap`）里：

```rust
#[derive(Clone, Default)]
struct MyState {
    cursor: usize,
}

let id = ui.make_persistent_id("my_widget");

// 读（没存过就是 None）
let mut state: MyState = ui.ctx().data(|d| d.get_temp(id)).unwrap_or_default();
// 写
ui.ctx().data_mut(|d| d.insert_temp(id, state));

// 或者直接拿可变引用，没有就用 Default 插一个
ui.ctx().data_mut(|d| {
    let state = d.get_temp_mut_or_default::<MyState>(id);
    state.cursor += 1;
});
```

- `ctx.data` / `ctx.data_mut` 是 `ctx.memory(|m| &m.data)` 的快捷方式，操作的是 `IdTypeMap`。
- 键是 **ID + 类型**：同一个 ID 可以存不同类型的值，互不覆盖。读写时类型要一致（别一边存 `Option<T>` 一边按 `T` 取）。
- `get_temp` 需要 `Clone`；`insert_temp` 需要 `Clone + Send + Sync + 'static`。
- 临时数据不会写盘。需要持久化（重启还在）的话用 `get_persisted` / `insert_persisted`（注意 `get_persisted` 要 `&mut`，所以只能走 `data_mut`），值的类型在打开 `egui/persistence` 特性（`eframe` 的 `persistence` 特性会带上它，不是默认开启）时还要实现 `serde::Serialize + Deserialize`。

## 11.7 检测重复 ID

如果你写控件时不小心撞了 ID，egui 在 **debug 构建**里不会 panic，而是在界面上给两个控件画红框，并标出 `🔥 Double use of widget ID …`（由 `egui::Options::warn_on_id_clash` 控制，debug 下默认开）。release 下不检查。

管理 ID 的几个方法：

| 方法                          | 用途                                                                      |
| ----------------------------- | ------------------------------------------------------------------------- |
| `ui.make_persistent_id(salt)` | 稳定 ID（= `ui.scope_id().with(salt)`），需要跨帧存状态时用它             |
| `ui.next_auto_id()`           | 下一个控件将得到的自动 ID；**不稳定**，增删前面的控件就会变，别拿来存状态 |
| `ui.auto_id_with(salt)`       | `next_auto_id().with(salt)`，同样不稳定                                   |
| `ui.push_id(salt, \|ui\| ..)` | 开一个新的 ID 作用域，循环里放同样的控件时用                              |
| `ui.scope_id()`               | 当前作用域的 ID（旧的 `ui.id()` 已弃用）                                  |

0.37 起造 ID 有两个选择：`Id::unique("my_widget")`（全局唯一，适合自己就是一个独立世界的东西）和 `IdSalt::new("row")`（只在本层唯一，配合 `id.with_salt(...)` 用；`id.with("row")` 是它的简写）。旧的 `Id::new` 已弃用。

## 11.8 发布你的控件

如果你写了一个有用的控件，可以独立成 crate 发布到 crates.io。社区维护的第三方控件清单见 <https://github.com/emilk/egui/wiki/3rd-party-egui-crates>。

## 11.9 小结

写自定义控件的口诀：

> **算大小 → 分配空间 → 处理交互 → 画 → 返回 Response**

记住这几步（官方说四步，最后的返回不算在内），看任何 egui 控件源码都能看懂。源码里 `crates/egui/src/widgets/` 下的 `button.rs`、`slider.rs`、`checkbox.rs` 都是这么写的，建议挑一个完整读一遍。

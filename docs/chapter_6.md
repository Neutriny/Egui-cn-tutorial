# 第六章 布局

egui 的布局系统简单但灵活。核心是 `Layout` 和 `Ui` 上的一组 `horizontal`/`vertical` 方法。

## 6.1 默认布局

每个 `Ui` 有一个 `Layout`，决定新加的控件往哪个方向排。`Layout::default()` 是 `top_down(Align::Min)`（从上往下，左对齐）。子 `Ui` 默认继承父 `Ui` 的布局，`horizontal`、`vertical` 等方法则会换成自己指定的布局。

```rust
// 等价于默认行为
ui.label("第一行");
ui.label("第二行");
ui.label("第三行");
```

## 6.2 横向布局

```rust
ui.horizontal(|ui| {
    ui.label("名字:");
    ui.text_edit_singleline(&mut name);
    ui.button("确定");
});
```

`horizontal` 闭包里是一个新的 `Ui`，它的 `Layout` 是 `left_to_right(Align::Center)`（控件在竖直方向居中）。闭包结束后回到外层 `Ui`，光标换行到下一行。

注意：**横向布局里高度按最高的那个控件算**，初始高度是 `ui.spacing().interact_size.y`（默认 20）。

横向布局的几个变体：

| 方法                                 | 区别                           |
| ------------------------------------ | ------------------------------ |
| `ui.horizontal(\|ui\| ...)`          | 控件竖直居中，高度由内容撑开   |
| `ui.horizontal_centered(\|ui\| ...)` | 占满可用高度，再把控件竖直居中 |
| `ui.horizontal_top(\|ui\| ...)`      | 控件顶部对齐                   |
| `ui.horizontal_wrapped(\|ui\| ...)`  | 自动换行，见 6.4               |

## 6.3 竖向布局

```rust
ui.vertical(|ui| {
    ui.label("上");
    ui.label("下");
});
```

虽然默认就是竖向，但显式 `vertical` 在父 `Ui` 是横向时很有用：把几个控件竖着叠成一“格”，再和别的控件横着摆。它用的是 `top_down(Align::Min)`。

竖向布局的变体：

| 方法                                         | 区别                     |
| -------------------------------------------- | ------------------------ |
| `ui.vertical(\|ui\| ...)`                    | 左对齐                   |
| `ui.vertical_centered(\|ui\| ...)`           | 控件水平居中             |
| `ui.vertical_centered_justified(\|ui\| ...)` | 水平居中，且控件撑满宽度 |

## 6.4 自动换行

```rust
ui.horizontal_wrapped(|ui| {
    for i in 0..50 {
        ui.button(format!("btn {i}"));
    }
});
```

`horizontal_wrapped` 会像文字一样换行——一行排满后自动到下一行。想强制换行，调用 `ui.end_row()`；想固定行高，调用 `ui.set_row_height(h)`。

可以先把间距设为 0 来去掉标签之间的空格（典型场景：radio 按钮紧贴文字）：

```rust
ui.horizontal_wrapped(|ui| {
    ui.spacing_mut().item_spacing.x = 0.0;
    ui.radio_value(&mut v, false, "Off");
    ui.radio_value(&mut v, true, "On");
});
```

## 6.5 指定布局

`Layout` 有这些构造函数（见 `crates/egui/src/layout.rs`，即本机 `egui-0.37.0/src/layout.rs`）：

```rust
egui::Layout::top_down(align)              // 从上往下，align 是水平对齐
egui::Layout::bottom_up(align)             // 从下往上，align 是水平对齐
egui::Layout::left_to_right(align)         // 从左往右，align 是垂直对齐
egui::Layout::right_to_left(align)         // 从右往左，align 是垂直对齐
egui::Layout::top_down_justified(align)    // 从上往下，控件撑满宽度
egui::Layout::centered_and_justified(dir)  // 只放一个控件，并撑满、居中
egui::Layout::from_main_dir_and_cross_align(dir, align) // 自己指定 egui::Direction
```

只有 `top_down_justified` 这一个现成的“justified”构造函数，没有 `left_to_right_justified`。其它组合用 `with_*` 链式方法拼：

| 方法                        | 作用                   |
| --------------------------- | ---------------------- |
| `.with_main_wrap(bool)`     | 主方向放不下时是否换行 |
| `.with_main_align(align)`   | 主轴上的对齐           |
| `.with_cross_align(align)`  | 交叉轴上的对齐         |
| `.with_main_justify(bool)`  | 主轴方向撑满可用空间   |
| `.with_cross_justify(bool)` | 交叉轴方向撑满可用空间 |

`justified` 的意思是“让子控件尽量填满可用空间”：

```rust
ui.with_layout(egui::Layout::top_down_justified(egui::Align::Center), |ui| {
    ui.button("我会被撑宽");
    ui.button("我也是");
});

// 横向布局里让控件撑满高度，要自己拼
let layout = egui::Layout::left_to_right(egui::Align::Center).with_cross_justify(true);
```

> `ui.with_layout` 开出来的子 `Ui` 会**占满所有剩余空间**。只想占一小块时用 `ui.allocate_ui_with_layout(size, layout, ...)`。

## 6.6 对齐

`Align` 只有三个取值，含义由所在位置决定：

```rust
pub enum Align {
    Min,    // 左端 / 顶端
    Center, // 居中
    Max,    // 右端 / 底端
}
```

在竖向布局里 `Layout::top_down(align)` 的 `align` 管水平方向；在横向布局里 `Layout::left_to_right(align)` 的 `align` 管垂直方向，即布局的“交叉轴”。另外有别名常量 `Align::LEFT`、`Align::RIGHT`、`Align::TOP`、`Align::BOTTOM`，分别等于 `Min`、`Max`、`Min`、`Max`。

`Align2` 是二维对齐，内部是 `[水平, 垂直]` 两个 `Align`，有现成的常量，例如 `Align2::CENTER_CENTER`、`Align2::LEFT_TOP`、`Align2::RIGHT_BOTTOM`。

## 6.7 列：`columns`

```rust
ui.columns(3, |cols| {
    cols[0].label("第 1 列");
    cols[1].label("第 2 列");
    cols[2].label("第 3 列");
});
```

每列宽度相等（可用宽度减去间距后均分）。每列是一个独立的子 `Ui`，布局为 `top_down_justified(Align::Min)`，所以列里的按钮会撑满列宽。闭包拿到的是 `&mut [Ui]`，`columns` 返回闭包的返回值。

## 6.8 Grid（网格）

`Grid` 适合做表单、表格。它会自动对齐每列宽度。

```rust
egui::Grid::new("my_grid").show(ui, |ui| {
    ui.label("姓名:");
    ui.text_edit_singleline(&mut name);
    ui.end_row();

    ui.label("年龄:");
    ui.add(egui::Slider::new(&mut age, 0..=120));
    ui.end_row();

    ui.label("邮箱:");
    ui.text_edit_singleline(&mut email);
    ui.end_row();
});
```

要点：

- 每行末尾调 `ui.end_row()`。
- `Grid::new(id_salt)` 的参数是**局部**唯一的 ID 盐（任何 `Hash + Debug` 都行），同一个父 `Ui` 里两个 `Grid` 别用相同的盐。同 ID 的 `Grid` 跨帧记住列宽。
- 一个格子里想放多个控件，用 `ui.horizontal` / `ui.vertical` 包起来。格子内容默认左对齐、竖直居中。
- `Grid` 第一次出现会猜列宽，可能错位一帧——它会调用 `ctx.request_discard("new Grid")` 自己多跑一个 pass 纠正，用户看不到。

`Grid` 的常用 builder：

```rust
egui::Grid::new("settings")
    .num_columns(2)
    .spacing([20.0, 8.0])
    .striped(true)            // 隔行换色
    .min_col_width(80.0)
    .show(ui, |ui| { /* ... */ });
```

| 方法                                              | 作用                                                  | 默认值                                |
| ------------------------------------------------- | ----------------------------------------------------- | ------------------------------------- |
| `.num_columns(n)`                                 | 声明列数；最后一列会扩展去占满父 `Ui` 的剩余宽度      | 不限                                  |
| `.striped(bool)`                                  | 隔行换底色                                            | 取 `Visuals::striped`（默认 `false`） |
| `.min_col_width(w)`                               | 每列最小宽度                                          | `interact_size.x`（40）               |
| `.min_row_height(h)`                              | 每行最小高度                                          | `interact_size.y`（20）               |
| `.max_col_width(w)`                               | 每列的软上限宽度，超过则文字换行                      | 无限                                  |
| `.spacing(v)`                                     | 列间距/行间距，接受 `[f32; 2]` 或 `Vec2`              | `item_spacing`（8, 3）                |
| `.start_row(n)`                                   | 起始行号；配合 `ScrollArea::show_rows` 时让斑马纹不跳 | 0                                     |
| `.with_row_color(\|row, style\| Option<Color32>)` | 自定义每行底色                                        | 无                                    |

## 6.9 间距与留白

```rust
// 调整后续控件的间距
ui.spacing_mut().item_spacing = egui::vec2(8.0, 4.0);
ui.spacing_mut().indent = 16.0;

// 手动留白：沿当前布局的主方向前进
ui.add_space(10.0);              // 竖向布局里是竖向留白 10
ui.horizontal(|ui| {
    ui.add_space(20.0);          // 横向布局里是横向留白 20
    ui.label("缩进了 20");
});

// 让这个 Ui 至少占满当前可用宽度（比如侧边栏可拖拽时）
ui.take_available_width();
```

> `spacing_mut()` 的改动对当前 `Ui` 及之后的子 `Ui` 一直生效。只想临时改，放进 `ui.scope(|ui| { ... })`。
>
> 默认值（`egui-0.37.0/src/style.rs`）：`item_spacing = (8.0, 3.0)`，`indent = 18.0`，`interact_size = (40.0, 20.0)`。`item_spacing` 是在控件**之后**插入的，所以想拉开 A 和 B 之间的距离，要在加 A **之前**改。
>
> `ui.allocate_space(size)` 是更底层的“占一块空间”，返回 `(Id, Rect)`。需要留白时优先用 `add_space`。

## 6.10 方向感知

`Layout` 的字段都是 `pub`（`main_dir`、`main_wrap`、`main_align`、`main_justify`、`cross_align`、`cross_justify`），也有对应的检查方法：

| 方法                                      | 含义                                                                              |
| ----------------------------------------- | --------------------------------------------------------------------------------- |
| `main_dir()`                              | 主方向，`egui::Direction`：`LeftToRight` / `RightToLeft` / `TopDown` / `BottomUp` |
| `is_horizontal()` / `is_vertical()`       | 主方向是否横向 / 竖向                                                             |
| `main_wrap()`                             | 是否自动换行                                                                      |
| `cross_align()` / `cross_justify()`       | 交叉轴的对齐 / 是否撑满                                                           |
| `horizontal_align()` / `vertical_align()` | 水平 / 垂直方向上实际生效的对齐                                                   |

写自适应控件时偶尔会用到，用 `ui.layout()` 拿到当前 `Ui` 的 `Layout`：

```rust
if ui.layout().is_horizontal() {
    // 横向时的画法
}
```

> `Layout` 上没有 `cross_dir()`，也没有 `horizontal()` / `vertical()`，后两者要写成 `is_horizontal()` / `is_vertical()`。

## 6.11 居中一段内容

最省事的是 `vertical_centered`（水平居中）和 `centered_and_justified`（只放一个控件，撑满并居中）：

```rust
// 水平居中
ui.vertical_centered(|ui| {
    ui.button("水平居中");
});

// 一个控件占满并居中，闭包里只能放一个控件
ui.centered_and_justified(|ui| {
    ui.label("正中间");
});
```

自己控制时的两种套路：

```rust
// 套路 1：先留白一半（需要已知控件宽度）
ui.horizontal(|ui| {
    let space = (ui.available_width() - button_width) * 0.5;
    ui.add_space(space);
    ui.button("居中");
});

// 套路 2：直接指定布局，等价于 vertical_centered
ui.with_layout(egui::Layout::top_down(egui::Align::Center), |ui| {
    ui.button("水平居中");
});
```

## 6.12 两端对齐（sides）

```rust
ui.horizontal(|ui| {
    ui.label("左");
    ui.with_layout(egui::Layout::right_to_left(egui::Align::Center), |ui| {
        ui.button("右");
    });
});
```

egui 也提供了 `egui::Sides` 容器（见 `crates/egui/src/containers/sides.rs`）来简化这个场景：

```rust
egui::Sides::new().show(ui,
    |ui| { ui.label("左"); },
    |ui| { ui.button("右"); },
);
```

左边控件从左往右加，右边控件从右往左加（所以右边先加的会排在最右）。`show` 返回 `(左闭包返回值, 右闭包返回值)`。

| 方法                                           | 作用                                                 |
| ---------------------------------------------- | ---------------------------------------------------- |
| `.height(h)`                                   | 最小高度，内容在其中竖直居中；默认 `interact_size.y` |
| `.spacing(s)`                                  | 左右之间的最小间隙；默认 `item_spacing.x`            |
| `.extend()`                                    | 默认。左右各自撑开，先加左边                         |
| `.shrink_left()`                               | 空间不够时压缩左边，先加右边                         |
| `.shrink_right()`                              | 空间不够时压缩右边，先加左边                         |
| `.truncate()` / `.wrap()` / `.wrap_mode(mode)` | 被压缩那一侧的文字截断 / 换行（`extend` 下无效）     |

## 6.13 布局原则总结

- 默认竖向，需要横向就 `ui.horizontal`。
- 子 UI 闭包结束后，光标移到下一行/列。
- 表格用 `Grid`。
- 想撑满用 `justified`，或 `ui.take_available_width()` / `ui.take_available_space()`。
- 居中用 `vertical_centered` / `centered_and_justified`，或者“先留白一半”。

布局在 egui 里是“即时”的——你看到的光标位置就是它现在画到哪了，没有 DOM 那种“等回流”。

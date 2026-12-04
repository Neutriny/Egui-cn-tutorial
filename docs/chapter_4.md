# 第四章 核心概念

egui 有几个核心类型，理解了它们，看 egui 文档就轻松了。

## 4.1 `Context`：全局上下文

`Context` 是 egui 的“大脑”，存着所有跨帧的状态：字体、样式、输入、内存、动画等。按惯例变量名写成 `ctx`。

特点：

- 可以被克隆（内部是 `Arc<RwLock<..>>`），克隆是廉价的。
- 所有方法都是 `&self`，靠内部锁保证安全。读数据一律用**闭包形式**，锁在闭包结束时自动释放：

```rust
let a_down = ctx.input(|i| i.key_down(egui::Key::A));
```

真正会死锁的写法，是在闭包**里面**再碰 `ctx`（或者调用 `Response` 的方法，它内部也持有一个 `Context`）：

```rust
ctx.input(|i| {
    // 错误示范：闭包持有锁，这里再用 ctx 会死锁
    let _ = ctx.input(|j| j.pointer.any_down());
});

// 正确：先把需要的值取出来，闭包外再用
let pos = ctx.input(|i| i.pointer.hover_pos());
```

> 源码出处：`egui-0.37.0/src/context.rs` 中 `Context::input` 的文档注释就是这个警告。

`Context` 的常用方法：

| 方法                                                     | 作用                                                                     |
| -------------------------------------------------------- | ------------------------------------------------------------------------ |
| `ctx.input(\|i\| ...)`                                   | 读输入（键盘、鼠标）                                                     |
| `ctx.input_mut(\|i\| ...)`                               | 读写输入（如消费快捷键）                                                 |
| `ctx.memory(\|m\| ...)` / `ctx.data(\|d\| ...)`          | 读 `Memory` / 按 `Id` 存取的数据                                         |
| `ctx.global_style()`                                     | 读全局样式，返回 `Arc<Style>`                                            |
| `ctx.global_style_mut(\|style\| ...)`                    | 改全局样式（当前主题）                                                   |
| `ctx.set_global_style(style)`                            | 整个替换全局样式                                                         |
| `ctx.all_styles_mut(\|style\| ...)`                      | 同时改深色和浅色两套样式                                                 |
| `ctx.set_visuals(visuals)`                               | 只替换当前主题的 `Visuals`                                               |
| `ctx.set_theme(theme)` / `ctx.theme()`                   | 设置/读取主题（深色/浅色）                                               |
| `ctx.fonts(\|f\| ...)`                                   | 读字体信息（闭包参数是 `&FontsView`）                                    |
| `ctx.set_fonts(FontDefinitions)`                         | 整体替换字体（下一 pass 生效）                                           |
| `ctx.add_font(FontInsert)`                               | 追加一个字体，保留已有字体                                               |
| `ctx.request_repaint()`                                  | 请求再画一帧；任何线程都能调                                             |
| `ctx.request_repaint_after(duration)`                    | 延迟一段时间再重绘                                                       |
| `ctx.request_discard(reason)`                            | 请求丢弃本 pass 并重跑，`reason` 是调试用的说明文字                      |
| `ctx.read_response(id)`                                  | 在添加控件**之前**读它的 `Response`，返回 `Option<Response>`（高级用法） |
| `ctx.content_rect()`                                     | 可安全放内容的区域（已避开系统状态栏、刘海等）                           |
| `ctx.set_zoom_factor(f)` / `ctx.set_pixels_per_point(p)` | 整体缩放                                                                 |
| `ctx.send_viewport_cmd(cmd)`                             | 控制窗口（标题、大小、关闭等）                                           |

> `Context` 在 0.37 里**没有** `style()` / `set_style()`。`style()`、`style_mut()`、`set_style()` 现在是 `Ui` 的方法，只影响这个 `Ui` 及其子级；全局样式用上表的 `global_style*`。
>
> `request_discard` 受 `Options::max_passes`（默认 2）限制，可能被拒绝。`Grid` 第一次出现时就是靠它掩盖“猜错列宽”的那一帧。

## 4.2 `Ui`：当前正在排的区域

`Ui` 表示“屏幕上一块正在被填充的区域”。你拿到一个 `&mut Ui`，就能往里加控件。

`Ui` 内部维护这些状态，都通过方法读取：

| 状态       | 读取方法        | 含义                                     |
| ---------- | --------------- | ---------------------------------------- |
| 已占用矩形 | `ui.min_rect()` | 所有控件撑出的最小矩形，只增不减         |
| 软上限     | `ui.max_rect()` | 文字会在这里换行；放不下的控件会把它撑大 |
| 光标       | `ui.cursor()`   | 下一个控件放在哪                         |
| 布局       | `ui.layout()`   | 决定控件是横着排、竖着排、还是别的       |
| ID 作用域  | `ui.scope_id()` | 给“有持久状态的控件”当 ID 前缀，帧间稳定 |

常用方法非常多，列举一些：

| 方法                                  | 作用                                              |
| ------------------------------------- | ------------------------------------------------- |
| `ui.label("...")`                     | 放一段文字                                        |
| `ui.button("...")`                    | 按钮，返回 `Response`                             |
| `ui.add(widget)`                      | 加任意实现 `Widget` 的控件                        |
| `ui.horizontal(\|ui\| ...)`           | 横着排                                            |
| `ui.vertical(\|ui\| ...)`             | 竖着排                                            |
| `ui.horizontal_wrapped(\|ui\| ...)`   | 横着排并自动换行                                  |
| `ui.with_layout(layout, \|ui\| ...)`  | 指定布局（会占满剩余空间）                        |
| `ui.scope(\|ui\| ...)`                | 开一个子 `Ui`，里面改样式不影响外面               |
| `ui.add_space(amount)`                | 沿当前主方向留白                                  |
| `ui.allocate_space(size)`             | 占一块空间，返回 `(Id, Rect)`                     |
| `ui.allocate_exact_size(size, sense)` | 申请固定大小，返回 `(Rect, Response)`             |
| `ui.separator()`                      | 分隔线                                            |
| `ui.spacing()` / `ui.spacing_mut()`   | 间距等微调                                        |
| `ui.style()` / `ui.style_mut()`       | 样式                                              |
| `ui.painter()`                        | 拿到画笔，直接画                                  |
| `ui.ctx()`                            | 拿到 `Context`                                    |
| `ui.available_size()`                 | 还剩多少空间                                      |
| `ui.make_persistent_id(...)`          | 造一个帧间稳定的 ID（`ui.scope_id().with(salt)`） |

## 4.3 `Id`：唯一标识

`Id` 用来给“egui 需要自己存的状态”打标签。比如：

- 窗口位置（按窗口 ID 存）。
- 折叠头是展开还是收起。
- 滚动距离。
- 哪个滑块正在被拖。

大部分时候 `Id` 自动生成：由父 `Ui` 的 ID 加上“这是第几个控件”算出来，所以**前面增删控件会让它变化**。对滑块、按钮这种只在拖动期间需要 ID 的控件，这就够了。需要跨帧记住状态、或同一位置有多个相似控件时，才手动给：

```rust
ui.push_id("my_unique_id", |ui| {
    // 这里面的控件 ID 都会带上 "my_unique_id" 前缀
});

// 或者直接给 Window 指定 ID
// （`Id::new` 在 0.37 已弃用，改用 `Id::unique`）
egui::Window::new("Settings").id(egui::Id::unique("settings_window")).show(ctx, |ui| {
    // ...
});
```

`Id` 内部是个 `NonZeroU64`（高熵哈希值），可以从字符串、整数、元组等任何 `Hash + Debug` 的值造出来。

造 `Id` 的两条路，名字听着像但用途相反：

| 写法                                        | 唯一范围                                 | 典型用途                                               |
| ------------------------------------------- | ---------------------------------------- | ------------------------------------------------------ |
| `Id::unique(src)`                           | **全局唯一**，整个程序里不能重复         | 窗口、Area、Modal 等“全程序只有一份”的东西             |
| `IdSalt::new(src)` / 直接传 `impl AsIdSalt` | **局部唯一**，只需在同一个父 ID 下不重复 | `push_id`、`Grid::new`、`ScrollArea::id_salt` 等的参数 |
| `parent.with(salt)`                         | 由父 `Id` + salt 派生                    | 给某个父 ID 下的子控件造 ID                            |

要点：

- `src` 用元组比 `format!` 省分配：`Id::unique(("my_table_cell", row, column))`。
- `parent.with(salt)` 等价于 `parent.with_salt(IdSalt::new(salt))`；多层 salt 用一个元组 `parent.with((row, column))`，比 `.with(row).with(column)` 少哈希一次。
- 所以“只在同一个父 `Ui` 内需要唯一”说的是 **salt**；`Id::unique` 是全局的。

和 `Ui` 相关的几个 ID 方法：

| 方法                          | 稳定吗 | 用途                                                |
| ----------------------------- | ------ | --------------------------------------------------- |
| `ui.scope_id()`               | 稳定   | 存状态的 ID 基底：`ui.scope_id().with("my_widget")` |
| `ui.make_persistent_id(salt)` | 稳定   | 同上，等价于 `ui.scope_id().with(salt)`             |
| `ui.unique_id()`              | 不稳定 | 这个 `Ui` 的全局唯一 ID，只适合瞬时交互             |
| `ui.next_auto_id()`           | 不稳定 | 下一个控件将得到的自动 ID                           |

> `Id::new` 还在（只是 deprecated，内部直接转调 `Id::unique`），新代码用 `Id::unique` 或 `IdSalt::new`。
> 同理，`ui.id()` 在 0.37 也已弃用，改名为 `ui.scope_id()`。

## 4.4 `Response`：交互结果

每个控件返回一个 `Response`，告诉你“这个控件刚才被怎么操作了”。这是 egui 最核心的返回值。

`Response` 上常用方法（按 `egui-0.37.0/src/response.rs` 源码）：

| 方法                                              | 含义                                                                |
| ------------------------------------------------- | ------------------------------------------------------------------- |
| `clicked()`                                       | 被点击（在控件上按下并松开）；有键盘焦点时按 Space/Enter 也算       |
| `clicked_by(button)`                              | 被指定鼠标键点击（不含键盘触发）                                    |
| `secondary_clicked()`                             | 右键点击；触屏长按也算                                              |
| `double_clicked()` / `triple_clicked()`           | 双击 / 三击                                                         |
| `hovered()`                                       | 鼠标悬停；被按住拖动时即使移出也保持 `true`；禁用的控件恒为 `false` |
| `contains_pointer()`                              | 指针在它的矩形内且没被别的控件盖住；禁用的控件也可能为 `true`       |
| `drag_started()` / `drag_stopped()`               | 拖动开始 / 结束的那一帧                                             |
| `dragged()`                                       | 正在被拖动                                                          |
| `dragged_by(button)`                              | 被指定键拖动                                                        |
| `drag_delta()`                                    | 这一帧拖动了多少（`Vec2`）                                          |
| `total_drag_delta()`                              | 从拖动开始累计拖了多少（`Option<Vec2>`）                            |
| `interact_pointer_pos()`                          | 点击/拖动时的指针位置（没在交互则为 `None`）                        |
| `is_pointer_button_down_on()`                     | 指针键正按在它上面（含拖出控件之外），没有“点击还是拖动”的判定延迟  |
| `changed()`                                       | 控件标记了“数据变了”                                                |
| `mark_changed()`                                  | 控件主动标记“变了”（自定义控件用）                                  |
| `request_focus()` / `surrender_focus()`           | 申请/放弃键盘焦点                                                   |
| `has_focus()` / `gained_focus()` / `lost_focus()` | 是否有焦点 / 刚获得 / 刚失去                                        |
| `on_hover_text("...")`                            | 悬停时显示提示文字                                                  |
| `on_hover_ui(\|ui\| ...)`                         | 悬停时显示自定义 UI                                                 |
| `on_hover_cursor(CursorIcon::PointingHand)`       | 悬停时光标变形                                                      |
| `show_tooltip_text("...")`                        | **无条件**显示 tooltip（不管有没有悬停，教程高亮用）                |
| `context_menu(\|ui\| ...)`                        | 右键菜单；控件必须有 `Sense::click`                                 |
| `scroll_to_me(Option<Align>)`                     | 把我滚到可见                                                        |
| `widget_info(\|\| ...)`                           | 设置无障碍信息（屏幕阅读器）                                        |
| `labelled_by(id)`                                 | 把这个控件和某个 label 关联（无障碍）                               |
| `union(other)` 或 `a \| b`                        | 合并两个 `Response`                                                 |

> 0.37 没有 `Response::active()`。想知道“正在被交互”，用 `is_pointer_button_down_on()`，或者 `dragged()`。
>
> `Response` 内部带着一个 `Context` 的克隆，它的很多方法会拿锁，所以**不要**在 `ctx.input(|i| ...)` 这类闭包里调用。

例子：

```rust
let response = ui.button("Click me");
if response.clicked() {
    println!("点了");
}
```

`on_hover_*` 自己会判断是否悬停，不需要再包一层 `if response.hovered()`。它们消费 `self` 并返回 `Self`，所以可以链式调用：

```rust
let response = ui.button("Save")
    .on_hover_text("保存当前文件")
    .on_hover_cursor(egui::CursorIcon::PointingHand);
if response.clicked() {
    // ...
}
```

## 4.5 `Sense`：控件感知什么交互

每个控件有一个 `Sense`，告诉 egui “我关心哪些交互”。它是一个位标志（bitflags）类型，而不是三个 `bool` 字段：

```rust
// 概念上等价于：
// Sense::CLICK      = 1 << 0   // 点击
// Sense::DRAG       = 1 << 1   // 拖动
// Sense::FOCUSABLE  = 1 << 2   // 能不能拿键盘焦点
// Sense::HOVER      = 0        // 什么都不感知
let sense = egui::Sense::CLICK | egui::Sense::DRAG;
```

预设构造函数：

| 构造函数                            | 感知                                |
| ----------------------------------- | ----------------------------------- |
| `Sense::hover()`                    | 什么都不感知，只能被悬停            |
| `Sense::click()`                    | 点击 + 可聚焦。按钮默认是这个       |
| `Sense::drag()`                     | 拖动 + 可聚焦                       |
| `Sense::click_and_drag()`           | 点击 + 拖动 + 可聚焦                |
| `Sense::focusable_noninteractive()` | 只可聚焦（给读屏用），不可点击/拖动 |

> 想要“只点击、但不可聚焦”，直接用常量 `Sense::CLICK`（同理 `Sense::DRAG`）。
>
> `click_and_drag()` 有延迟：按下时 egui 不知道是点击还是拖动，要等指针移动一小段距离或松开才能判定。

查询方法：`senses_click()`、`senses_drag()`、`is_focusable()`、`interactive()`（点击或拖动任一）。

为什么这重要？因为**只有声明了对应 Sense 的控件才会“消费”对应的事件**。

比如 `Button` 只有 `Sense::click`，所以你拖动一个按钮时它不会响应 `dragged()`，拖动事件会“穿过”按钮，传到它后面支持拖动的控件。这就是 `ScrollArea` 能在按钮上拖动滚动的原因。注意默认只在检测到触屏时才开启“拖内容滚动”（`DragScroll::OnTouch`），鼠标用户要用 `ScrollArea::scroll_source(...)` 改。

你可以在自己的控件里用 `ui.allocate_exact_size(size, sense)` 或 `ui.interact(rect, id, sense)` 来指定 Sense；对已经加好的控件，可以用 `response.interact(sense)` 追加感知。

## 4.6 `InnerResponse`

有些容器（如 `horizontal`、`Window::show`）返回 `InnerResponse<R>`，它包含两样东西：

```rust
pub struct InnerResponse<R> {
    pub inner: R,           // 闭包里返回的值
    pub response: Response, // 容器本身的 Response
}
```

用法：

```rust
let result = ui.horizontal(|ui| {
    ui.button("A");
    ui.button("B");
    "horizontal finished" // 闭包返回值
});
println!("{}", result.inner);        // "horizontal finished"
println!("{:?}", result.response.rect); // 这一行整体的矩形
```

> `Window::show` 返回的是 `Option<InnerResponse<Option<R>>>`：用 `.open(&mut false)` 关闭时是 `None`，被折叠时 `inner` 是 `None`。
>
> `horizontal` 等容器返回的 `response` 只检查了悬停，可以用来挂 tooltip，但不会有点击。

## 4.7 数据流总结

把上面这些串起来，egui 一帧的流程是：

```text
1. eframe 收集输入 → 喂给 Context
2. eframe 先调用 App::logic(ctx, frame)（可选，里面不能画 UI），再调用你的 App::ui(ui, frame)
3. 你写 UI 代码：
   - ui.button(...) → egui 现场排版 + 交互检测 + 加入绘制列表 → 返回 Response
   - 你根据 Response 改自己的状态
4. egui 把这一帧的绘制列表（shapes）tessellate 成三角形
5. eframe 用 glow/wgpu 把三角形画到屏幕
6. 下一帧回到第 1 步
```

记住这个循环，看任何 egui 代码都不会迷路。

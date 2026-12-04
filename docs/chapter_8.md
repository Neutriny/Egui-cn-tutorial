# 第八章 文本编辑

`TextEdit` 是 egui 的文本编辑控件，源码在 `crates/egui/src/widgets/text_edit/`。功能比看起来强：单行/多行、复制粘贴、撤销重做、emoji、密码框、可选可编辑文本等。

## 8.1 最常用形式

```rust
// 单行
let mut name = String::new();
ui.text_edit_singleline(&mut name);

// 多行
let mut notes = String::new();
ui.text_edit_multiline(&mut notes);
```

## 8.2 完整 builder

`TextEdit` 是 builder。需要更多控制时用 `ui.add`：

```rust
ui.add(
    egui::TextEdit::singleline(&mut password)
        .password(true)
        .hint_text("输入密码")
        .desired_width(200.0)
        .interactive(true)
        .text_color(egui::Color32::WHITE)
        .char_limit(32)
);
```

多行：

```rust
ui.add(
    egui::TextEdit::multiline(&mut code)
        .code_editor()              // 等宽字体 + Tab 插入制表符（没有行号）
        .desired_width(f32::INFINITY)
        .desired_rows(10)
);
```

完整的 builder 方法：

| 方法                                                           | 作用                                                                    |
| -------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `singleline(&mut s)` / `multiline(&mut s)`                     | 构造。单行按回车会失去焦点，多行按回车换行（没有 `TextEdit::new`）      |
| `.hint_text(..)`                                               | 为空时显示的提示文字                                                    |
| `.prefix(..)` / `.suffix(..)`                                  | 在可编辑文字前 / 后面固定显示内容                                       |
| `.password(bool)`                                              | 隐藏字符并禁止复制                                                      |
| `.interactive(bool)`                                           | `false` 时只读，既不能编辑也不能选中。想灰掉整个控件用 `ui.add_enabled` |
| `.font(..)`                                                    | 传 `TextStyle` 或 `FontId`                                              |
| `.text_color(c)` / `.text_color_opt(opt)`                      | 文字颜色                                                                |
| `.background_color(c)`                                         | 背景色                                                                  |
| `.frame(Frame)` / `.margin(m)`                                 | 边框和内边距                                                            |
| `.desired_width(f32)` / `.desired_rows(n)` / `.min_size(Vec2)` | 尺寸。占满宽度用 `f32::INFINITY`                                        |
| `.align(Align2)`                                               | 内部文字对齐（`horizontal_align` / `vertical_align` 已弃用）            |
| `.clip_text(bool)`                                             | 超长文字裁切还是把控件擑宽。**仅单行有效**，单行默认 `true`             |
| `.char_limit(n)`                                               | 最多输入多少字符。源码注释写着**仅单行有效**                            |
| `.cursor_at_end(bool)`                                         | 首次获得焦点时光标在末尾（默认 `true`）还是开头                         |
| `.lock_focus(bool)`                                            | `true` 时 Tab 插入制表符，而不是跳到下一个控件                          |
| `.event_filter(EventFilter)`                                   | 精细控制哪些按键归输入框（见 8.8）                                      |
| `.return_key(Option<KeyboardShortcut>)`                        | 改回车键组合，传 `None` 可禁用。多行用它换行，单行用它失去焦点          |
| `.layouter(&mut f)`                                            | 自定义文字排版，用来做语法高亮                                          |
| `.id(Id)` / `.id_salt(x)`                                      | 显式指定 `Id`，用于循环里的多个输入框区分状态                           |
| `.show(ui)`                                                    | 不用 `ui.add`，改用它拿到 `TextEditOutput`（光标、galley 等）           |
| `.code_editor()`                                               | 等宽字体 + `lock_focus(true)`                                           |

## 8.3 TextBuffer trait

`TextEdit::singleline` / `multiline` 接受任何实现 `TextBuffer` 的类型，不只是 `String`。egui 自带的实现有 `String`、`Cow<str>` 和 `&str`（`&str` 是只读的，用来显示不可编辑的文字）。你可以给自己的字符串类型实现 `TextBuffer`，用 egui 来编辑它。

## 8.4 密码框

```rust
let mut pwd = String::new();
ui.add(egui::TextEdit::singleline(&mut pwd).password(true));
```

显示成圆点，并禁止从输入框里复制。

## 8.5 提示文字（hint_text）

输入框为空时显示的灰字：

```rust
ui.add(egui::TextEdit::singleline(&mut search).hint_text("搜索..."));
```

## 8.6 撤销/重做

`TextEdit` 内置撤销/重做，按 `Ctrl+Z` / `Ctrl+Y`（macOS 上是 `Cmd`）即可。状态按 `Id` 持久化。

## 8.7 选中文本

用户可以鼠标拖选。要程序化获取选区，最省事的是用 `.show(ui)` 拿到 `TextEditOutput`：

```rust
use egui::TextBuffer as _;

let output = egui::TextEdit::singleline(&mut s).show(ui);
if let Some(range) = output.cursor_range {
    let selected = s.char_range(range.as_sorted_char_range());
    ui.label(format!("选中了：{selected}"));
}
```

也可以直接读写持久化的状态（光标、撤销历史）：

```rust
let response = ui.add(egui::TextEdit::singleline(&mut s));
if let Some(state) = egui::TextEdit::load_state(&response.ctx, response.id) {
    let range = state.cursor.char_range(); // Option<CCursorRange>
}
```

`Label` 的文字默认就能选中复制。不想要时关掉：

```rust
ui.add(egui::Label::new("不能选中的文字").selectable(false));
// 或全局关闭
ui.style_mut().interaction.selectable_labels = false;
```

## 8.8 限制输入

egui 不直接提供“只能输数字”这类限制（单行的长度限制可以用 `.char_limit(n)`），其他自己在每帧检查并修正即可：

```rust
ui.text_edit_singleline(&mut input);
// 只保留数字
input.retain(|c| c.is_ascii_digit());
```

另一类“限制”是限制**哪些按键归输入框管**。`TextEdit` 默认方向键归输入框，Tab 和 Esc 则交给 egui 做键盘导航（Tab 切焦点，Esc 放弃焦点）。`event_filter` 能改变这个分配（0.36.2 新增）：

```rust
use egui::EventFilter;

// 把 tab 也捕获：按 Tab 在框里插制表符，而不是跳走焦点
let filter = EventFilter {
    tab: true,
    horizontal_arrows: true, // TextEdit 默认就是 true
    vertical_arrows: true,   // TextEdit 默认就是 true
    escape: false,           // Esc 仍能退出焦点
};
ui.add(egui::TextEdit::singleline(&mut code).event_filter(filter));
```

字段为 `true` 表示这个键被输入框**捕获**（Tab 会插入 `\t`），`false` 表示交给 egui 做焦点导航。

注意 `EventFilter::default()` 四个字段**全是 `false`**，与 `TextEdit` 自带的默认值（方向键为 `true`）不同。把 `EventFilter::default()` 直接传给 `.event_filter(..)`，方向键也会离开输入框，光标就动不了了。只想改一项时，把方向键两项显式写成 `true`，再用 `..Default::default()` 填其余。最简单的“Tab 插入制表符”直接用 `.lock_focus(true)`。

## 8.9 输入事件回调

`TextEdit` 没有传统的“onChange”回调。即时模式下你只需要在每帧之后看 `&mut s` 的值是否变了。如果要区分“用户按了回车”：

```rust
let r = ui.add(egui::TextEdit::singleline(&mut s));
if r.lost_focus() && ui.input(|i| i.key_pressed(egui::Key::Enter)) {
    // 用户按回车了
    submit(&s);
}
```

`Response::lost_focus()` 表示这个控件这一帧失去了焦点，配合按键检测就能模拟“回车提交”。

## 8.10 IME（中文输入法）

`TextEdit` 默认支持 IME。在桌面上由 `egui-winit` 处理 IME 事件。如果你写自定义控件想接 IME，看 `widgets/text_edit/` 里的实现。

## 8.11 代码编辑器

`TextEdit::multiline(...).code_editor()` 会切换成等宽字体，并让 Tab 插入制表符（`ui.code_editor(&mut s)` 是它的简写）。它**没有行号，也没有语法高亮**。要高亮自己用 `LayoutJob` 给文字上色：

```rust
use egui::text::LayoutJob;

let mut job = LayoutJob::default();
// 把字符串切片按 token 加进 job，每段指定颜色
job.append("fn ", 0.0, egui::TextFormat { color: egui::Color32::from_rgb(180, 120, 255), ..Default::default() });
job.append("main", 0.0, egui::TextFormat { color: egui::Color32::from_rgb(255, 200, 100), ..Default::default() });
// ...

ui.label(job);
```

要完整语法高亮，可以用 `syntect` 之类的 crate，配合 `egui_extras::syntect`。

## 8.12 多人协作 / 异步更新

`TextEdit` 直接绑定 `&mut String`。如果数据来自另一个线程，先把数据 clone 到 `App` 字段里再绑给它。改完之后再发回去。

## 8.13 控件大小

```rust
ui.add(
    egui::TextEdit::multiline(&mut s)
        .desired_width(400.0)    // 宽度
        .desired_rows(8)         // 行数
);
```

## 8.14 自动补全：CompletionPopup

命令面板、@ 提及、文件路径这类输入框都需要一个“边打边弹建议”的弹窗。0.37 把它做成了现成控件 `CompletionPopup`。

```rust
let commands = ["/help", "/clear", "/open"];

let output = egui::CompletionPopup::new(ui.make_persistent_id("prompt"))
    .show(
        ui,
        egui::TextEdit::singleline(&mut text).hint_text("输入 / 看命令"),
        |query| {
            // 只在行首弹
            if !query.is_at_start() {
                return vec![];
            }
            commands
                .iter()
                .filter(|command| command.starts_with(query.word))
                .map(|command| egui::Suggestion::new(format!("{command} ")))
                .collect()
        },
    );

if let Some(accepted) = output.accepted {
    println!("选中了 {}", accepted.insert);
}
```

`CompletionPopup` 和 `Suggestion` 的其他 builder 方法：

| 方法                                | 作用                                               |
| ----------------------------------- | -------------------------------------------------- |
| `CompletionPopup::word_boundary(f)` | 哪些字符算作单词分隔符，默认 `char::is_whitespace` |
| `CompletionPopup::align(RectAlign)` | 弹窗相对输入框的位置，默认 `TOP_START`             |
| `CompletionPopup::max_height(f32)`  | 弹窗最大高度，默认 200                             |
| `CompletionPopup::accept_keys(..)`  | 哪些键接受建议，默认 `Enter` 和 `Tab`              |
| `Suggestion::content(..)`           | 弹窗中显示的内容，与实际插入的 `insert` 分开       |
| `Suggestion::description(..)`       | 在建议最右侧加一段淡色说明                         |

行为要点：

- 第一个参数是 `Id`，它同时给内部的 `TextEdit` 和弹窗状态用。一个界面里有多个补全框就用 `ui.make_persistent_id(...)` 区分。
- 那个闭包每帧调一次，拿到 `query`（当前光标下的词 `query.word`、`query.is_at_start()` 等），你返回 `Vec<Suggestion>`。
- Enter / Tab 接受，Esc 关闭，上下键选择，鼠标也能点。键盘焦点始终留在输入框里，不会“抢”焦点。
- 弹窗打开时 Tab 和 Esc 会被它接管（尽管用了 `event_filter`）。

## 8.15 小结

`TextEdit` 是个功能比较全的编辑控件。日常用法：

- 单行：`ui.text_edit_singleline(&mut s)`
- 多行：`ui.text_edit_multiline(&mut s)`
- 密码：加 `.password(true)`
- 提示：加 `.hint_text(...)`
- 代码风格：加 `.code_editor()`
- 检测回车：`r.lost_focus() && ui.input(|i| i.key_pressed(Key::Enter))`

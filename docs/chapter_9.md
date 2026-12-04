# 第九章 图片

egui 在 `crates/egui/src/widgets/image.rs` 提供了 `Image` 控件。

> 先说结论：**所有图片（包括 `include_image!`）都要先装加载器**，否则什么都不会显示。装法见 9.1。

## 9.1 先装加载器

egui 本身只负责“把纹理画出来”，把字节解码成纹理的工作交给加载器。官方提供的是 `egui_extras::install_image_loaders`。

```toml
[dependencies]
egui_extras = { version = "0.37", features = ["all_loaders"] }
image = { version = "0.25", features = ["png", "jpeg"] } # 按需开启要支持的格式
```

```rust
eframe::run_native(
    "app",
    options,
    Box::new(|cc| {
        egui_extras::install_image_loaders(&cc.egui_ctx);
        Ok(Box::new(MyApp::default()))
    }),
)
```

`install_image_loaders` 装哪些加载器，取决于 `egui_extras` 开了哪些 feature（源码：`egui_extras-0.37.0/src/loaders.rs`）：

| feature        | 作用                              |
| -------------- | --------------------------------- |
| `file`         | `file://` 加载器（非 wasm）       |
| `http`         | `http://`、`https://` 加载器      |
| `image`        | 用 `image` crate 解码 png/jpeg 等 |
| `gif` / `webp` | 动图（9.6）                       |
| `svg`          | `.svg`（9.7）                     |
| `all_loaders`  | 以上全开                          |

> 两头都要配：`egui_extras` 的 feature 决定“能读什么来源”，`image` crate 的 feature 决定“能解码什么格式”。只配一头，图片照样不显示。重复调用 `install_image_loaders` 是安全的。

加载是异步的：加载期间 `Image` 默认显示一个 spinner（见 9.5），加载完成后自动重绘。

## 9.2 最常用形式

### 编译时嵌入图片

```rust
ui.image(egui::include_image!("../assets/ferris.png"));
```

`include_image!` 在编译时把字节嵌进二进制，类型是 `ImageSource::Bytes`，URI 形如 `bytes://路径`。路径和 `include_bytes!` 一样，相对**当前源文件**。字节仍然要由 9.1 装的 `image` 加载器解码。

### 运行时加载文件

```rust
ui.image("file://assets/ferris.png");
ui.add(egui::Image::from_uri("file://assets/ferris.png"));
```

`file://` 后面是绝对路径，或相对**工作目录**的路径（等价于 `std::fs::read`）。

> 没有 `file://` 前缀的路径（如 `"assets/ferris.png"`）没有任何加载器认得，会加载失败。

### 从 URL 加载（网络）

```rust
ui.image("https://example.com/foo.png");
```

需要 `http` feature。

### ui.image 与 Image 的区别

- `ui.image(source)` 的参数是 `impl Into<ImageSource>`：`&str`、`String`、`include_image!`、`(TextureId, Vec2)`、`&TextureHandle` 都行。
- **`Image` 本身不是 `ImageSource`**，所以 `ui.image(egui::Image::from_uri(..))` 编译不过。要用 builder 就写 `ui.add(egui::Image::from_uri(..))`。

## 9.3 已有纹理（高级）

已有 `TextureId`（比如自己用 wgpu/glow 上传的），带上尺寸即可显示：

```rust
let texture_id: egui::TextureId = /* 来自集成 */;
ui.image((texture_id, egui::vec2(640.0, 480.0)));
```

典型场景：把 3D 场景渲染到纹理，再用 `ui.image` 显示在 egui 里。

自己在内存里生成像素时，用 `ctx.load_texture`，持有返回的 `TextureHandle`（Drop 时纹理被释放）：

```rust
let image = egui::ColorImage::from_rgba_unmultiplied([2, 2], &[255u8; 16]);
let handle: egui::TextureHandle =
    ui.ctx().load_texture("my_pixels", image, egui::TextureOptions::NEAREST);
ui.image(&handle);
```

> `texture_options` 对 `ImageSource::Texture` 无效，因为纹理已经建好了；采样方式要在 `load_texture` 时指定。

## 9.4 Image builder

```rust
ui.add(
    egui::Image::new(egui::include_image!("../assets/ferris.png"))
        .fit_to_exact_size(egui::vec2(200.0, 200.0))
        .tint(egui::Color32::from_white_alpha(180)) // 整体染色
        .corner_radius(egui::CornerRadius::same(8))
        .texture_options(egui::TextureOptions::LINEAR)
);
```

`Image` 的常用方法：

| 方法                                                | 作用                                                        |
| --------------------------------------------------- | ----------------------------------------------------------- |
| `fit_to_exact_size(size)`                           | 指定大小（`Vec2`）                                          |
| `fit_to_original_size(scale)`                       | 按图片原始尺寸 × scale                                      |
| `fit_to_fraction(fraction)`                         | 占可用空间的比例（`Vec2`，如 `vec2(0.5, 1.0)`）             |
| `shrink_to_fit()`                                   | 等价于 `fit_to_fraction(vec2(1.0, 1.0))`                    |
| `max_size(size)` / `max_width(w)` / `max_height(h)` | 大小上限                                                    |
| `maintain_aspect_ratio(bool)`                       | 是否保持长宽比（**要传参数**，默认 `true`）                 |
| `tint(color)`                                       | 整体染色（默认白色，即不染色）                              |
| `bg_fill(color)`                                    | 图片背后垫一层纯色，适合透明图                              |
| `uv(rect)`                                          | 只显示纹理的一部分（默认 `(0,0)`–`(1,1)`）                  |
| `rotate(angle, origin)`                             | 绕 `origin`（UV 空间，中心为 `Vec2::splat(0.5)`）顺时针旋转 |
| `corner_radius(r)`                                  | 圆角，接受 `CornerRadius` 或整数（如 `.corner_radius(5)`）  |
| `texture_options(opts)`                             | 采样方式（`LINEAR` / `NEAREST` 等）                         |
| `sense(Sense::click())`                             | 让图片可交互                                                |
| `alt_text(s)`                                       | 加载失败时显示，也给读屏软件用                              |
| `show_loading_spinner(bool)`                        | 本图是否显示加载动画                                        |

> `rotate` 和 `corner_radius` 互斥：设置其中一个会关掉另一个。

不设任何尺寸时，`Image` 默认是 `fit_to_fraction(1.0, 1.0)` + 保持长宽比，也就是**拉到当前可用空间那么大**（会放大，不只是缩小）。想要原图大小，请显式 `fit_to_original_size(1.0)`。

## 9.5 图片大小模式（ImageFit）

> 旧文档里的 `ImageFit::Contain / Cover / Fill / None` 和 `.image_fit(..)` 方法**在 0.37 里都不存在**。

`ImageFit` 只有三个变体，通过上一节的 `fit_to_*` 方法设置，不需要直接构造：

| 变体                 | 对应方法                            | 含义                                         |
| -------------------- | ----------------------------------- | -------------------------------------------- |
| `Original { scale }` | `fit_to_original_size(scale)`       | 原图像素尺寸 × scale（SVG 用其点尺寸）       |
| `Fraction(Vec2)`     | `fit_to_fraction` / `shrink_to_fit` | 可用空间 × 比例（**默认** `Fraction(1, 1)`） |
| `Exact(Vec2)`        | `fit_to_exact_size`                 | 固定尺寸                                     |

在 `fit` 算出目标尺寸后，再套用 `max_size`，最后由 `maintain_aspect_ratio` 决定是否保持比例。想要旧的几种效果：

| 想要                      | 写法                                                                                                                    |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 完整显示不变形（Contain） | `fit_to_exact_size(size)`，`maintain_aspect_ratio` 保持默认 `true`；图片缩放后**恰好放进** `size`，不会再额外占一块留白 |
| 拉伸填满（Fill）          | `fit_to_exact_size(size).maintain_aspect_ratio(false)`                                                                  |
| 原始尺寸（None）          | `fit_to_original_size(1.0)`                                                                                             |
| 裁剪填满（Cover）         | 没有内置，用 `.uv(rect)` 自己裁                                                                                         |

```rust
ui.add(
    egui::Image::new(source)
        .fit_to_exact_size(egui::vec2(200.0, 200.0))
        .maintain_aspect_ratio(false) // 拉伸
);
```

## 9.6 加载状态

`Image` 自己会处理加载状态：

- 加载中：显示 spinner，悬停提示 `Loading …`。全局开关是 `Visuals::image_loading_spinners`（默认 `true`），单图用 `show_loading_spinner(bool)`。
- 失败：画一个 ⚠，后面跟 `alt_text`，悬停提示失败原因。

所以大多数时候 `ui.add(image)` 就够了。想自己判断状态，用 `load_for_size`：

```rust
use egui::load::TexturePoll;

let max_size = egui::vec2(200.0, 200.0);
let image = egui::Image::from_uri(url).fit_to_exact_size(max_size);
match image.load_for_size(ui.ctx(), max_size) {
    Ok(TexturePoll::Pending { .. }) => {
        ui.spinner();
    }
    Ok(TexturePoll::Ready { .. }) => {
        ui.add(image);
    }
    Err(err) => {
        ui.label(format!("加载失败：{err}"));
    }
}
```

> `load_for_size` 返回 `Result<TexturePoll, LoadError>`：**加载中不是 `Err`**，而是 `Ok(TexturePoll::Pending { .. })`。所以不能用 `.is_err()` 判断“还没加载完”。`TexturePoll` 还有 `is_pending()` / `is_ready()`。

更细致的控制用 `ctx.try_load_texture(uri, texture_options, size_hint)`（`size_hint` 是 `egui::load::SizeHint`）。

## 9.7 GIF / WebP 动图

开启 `egui_extras` 的 `gif` / `webp` feature 后，`ui.image(uri)` 会自动播放动图，不用你管帧。

`egui` 暴露了几个辅助函数：`has_gif_magic_header(bytes)`、`has_webp_header(bytes)`、`decode_animated_image_uri(uri)`（拆出 `uri#帧号`）。

> 动图的 URI 要以 `.gif` / `.webp` 结尾（或字节头匹配），egui 才会按动图处理。

## 9.8 SVG

开启 `egui_extras` 的 `svg` feature（带文字用 `svg_text`，内嵌位图用 `svg_images`）。然后：

```rust
ui.add(egui::Image::from_uri("file://icon.svg"));
ui.image(egui::include_image!("../assets/icon.svg"));
```

SVG 加载器只认**带 `svg` 扩展名**的 URI；`Image` 会按最终显示尺寸重新栅格化，所以放大也不糊。

## 9.9 资源路径

| 写法                      | 路径相对于                     |
| ------------------------- | ------------------------------ |
| `include_image!("a.png")` | 当前源文件                     |
| `"file://a.png"`          | 程序的工作目录（或写绝对路径） |

官方完整示例在 egui 仓库里（不是 crates.io 包里），克隆仓库后运行：

```shell
cargo run -p images
```

里面有从 `include_image!`、文件、URL 加载图片的完整对照。

## 9.10 图片按钮

把图片放按钮里：

```rust
ui.add(
    egui::Button::image(egui::include_image!("../assets/icon.png"))
        .min_size(egui::vec2(48.0, 48.0))
);
// 或带文字
ui.add(
    egui::Button::image_and_text(egui::include_image!("../assets/icon.png"), "保存")
);
```

| 方法                                  | 作用                                             |
| ------------------------------------- | ------------------------------------------------ |
| `Button::image(img)`                  | 只有图片                                         |
| `Button::image_and_text(img, text)`   | 图片 + 文字                                      |
| `image_tint_follows_text_color(true)` | 单色图标跟随文字颜色（含悬停变化），默认 `false` |

## 9.11 小结

| 场景         | 写法                                                            |
| ------------ | --------------------------------------------------------------- |
| 必做         | `egui_extras::install_image_loaders(&cc.egui_ctx)` + 开 feature |
| 嵌入静态资源 | `ui.image(egui::include_image!("path.png"))`                    |
| 文件         | `ui.image("file://...")` 或 `ui.add(Image::from_uri(..))`       |
| 网络         | `ui.image("https://...")`，需 `http` feature                    |
| 已有纹理     | `ui.image((texture_id, size))` / `ui.image(&handle)`            |
| 指定大小     | `.fit_to_exact_size(vec2(w, h))`                                |
| 保持比例     | 默认就是；关掉用 `.maintain_aspect_ratio(false)`                |
| 染色         | `.tint(color)`                                                  |

95% 的场景是：装好加载器 + `ui.image(egui::include_image!(...))`。

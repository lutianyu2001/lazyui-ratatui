# lazyui-ratatui

<p align="right">
    <a href="../README.md">English</a> | <strong>中文</strong>
</p>

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Release](https://img.shields.io/github/release/lutianyu2001/lazyui-ratatui)](https://github.com/lutianyu2001/lazyui-ratatui/releases)
[![Crates.io Version](https://img.shields.io/crates/v/lazyui-ratatui)](https://crates.io/crates/lazyui-ratatui)<br>
[![CI](https://github.com/lutianyu2001/lazyui-ratatui/actions/workflows/ci.yml/badge.svg)](https://github.com/lutianyu2001/lazyui-ratatui/actions/workflows/ci.yml)
[![audit](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flutianyu2001%2Flazyui-ratatui%2Fbadges%2Faudit.json)](../SECURITY.md#ci)
[![pins](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flutianyu2001%2Flazyui-ratatui%2Fbadges%2Fpins.json)](../xtask/src/pins.rs)

一个基于 lazygit 外观的 [Ratatui](https://ratatui.rs) 小型组件库：标有焦点键和名称的圆角窗口、角落注释、窗口之间的箭头、可滚动的单行文本框、下拉列表、带建议列表的输入框，以及消息弹窗。它不是 lazygit 界面的一比一复刻：lazygit 有的部分照它的样子做，程序还需要的部分则是[自己的特性](#lazygit-之外)。

## 目录

- [概述](#概述)
- [功能特性](#功能特性)
- [安全审计](#安全审计)
- [前置要求](#前置要求)
- [安装](#安装)
- [用法](#用法)
- [API](#api)
- [测试](#测试)
- [兼容性](#兼容性)
- [免责声明](#免责声明)
- [许可证](#许可证)
- [作者](#作者)

## 概述

这些组件补上了 lazygit 外观的界面里 Ratatui 自带的 `Block` 和 `Paragraph` 留给程序自己处理的部分：与焦点键对应的窗口名称、底部边框上的注释、窗口之间的箭头、随光标滚动的文本框、在控件处展开的选项列表、下方带建议列表的输入框，以及屏幕中央的消息弹窗。它们和其他 Ratatui 组件一样绘制到 `Buffer` 上，只依赖 Ratatui 和 unicode-segmentation。

```text
╭─[1] Files────────╮   Window::new().name("1", "Files").note("[2 marked]")
│                  │
╰───────[2 marked]─╯

    ╰─┬────╯           arrow_down(buf, x, upper, lower, style)
╭─────▼────╮

<56789a>               Field::new(text, cursor).render(area, buf)

◂ English  ▸  en        Choice::new("English").note("en").width(8)

╭─────────────────────╮   Dropdown::new(&items).chosen(1).cursor(2)
│ ( ) System    auto  │
│ (*) English   en    │
│ ( ) 简体中文  zh-CN │
╰─────────────────────╯

╭  ▾  English   en    ╮   Dropdown::new(&items).chosen(1).cursor(1)
│ ( ) System    auto  │       .head("English", "en", row)
│ (*) English   en    │
│ ( ) 简体中文  zh-CN │
╰─────────────────────╯

╭─New branch name────────────────────╮   Prompt::new("New branch name", "al", 2)
│al                                  │       .suggestions("Suggestions", &branches)
╰────────────────────────────────────╯       .selected(1).focus_suggestions(true)
╭─Suggestions────────────────────────╮
│master                              │
│alpha                               │
│beta                                │
╰─────────────────────────────2 of 6─╯

╭─Confirm───────────╮   Message::new("Delete this branch?\nIt is not merged.")
│Delete this branch?│       .title("Confirm")
│It is not merged.  │
╰───────────────────╯
```

注：名字里的 "Lazy" 指 lazygit，与惰性求值无关。

## 功能特性

- 圆角窗口：左上角显示焦点键和名称（`[1] Files`），与 lazygit 一致，也可以放到右上角（`name_side(Side::Right)`）；右下角可加一条注释，都使用边框的样式
- 箭头：把一个窗口连到它下方的窗口（`┬`、`│`、`▼`）
- 单行文本框：文本过长时滚动以保持光标可见，并用高亮的 `<` / `>` 标出被截断的一侧，与 readline 的 horizontal-scroll-mode 相同
- 用两侧箭头切换的值（`◂ English ▸  en`）：值在一段宽度的正中，上下排列的控件共用这段宽度，箭头就排成两列，值变化时箭头不会移动；后面可带一条暗色的注释
- 下拉列表：在控件下方展开，下方放不下时改到上方；生效的选项前是 `(*)`，光标所在行高亮，每个选项后可带一条暗色的注释，选项多于行数时滚动并在角落显示 `4/9`。带表头时，列表像组合框一样与控件连成一体：它在控件那一行上的边框显示当前值，前面是 `▾`（`╭  ▾  English  en ╮`）
- 带建议列表的输入框：位于屏幕中央，位置和大小与 lazygit 相同；上面的窗口里是一行可编辑的文本，下面是左右边缘与它对齐的建议列表，列表随光标滚动并在角落显示 `2 of 15`；拥有焦点的那个窗口用焦点样式画边框
- 消息弹窗：位于屏幕中央，大小随文本而定；文本在空格处换行，屏幕行数不够时可以滚动
- 按字素簇计算宽度，与 Ratatui 绘制文本的方式一致，中日韩文字和单个 emoji 能够对齐；终端算法不同的文本在绘制时会被替换，所以组合 emoji 和国旗会显示得朴素一些（见 [SECURITY.md](../SECURITY.md)）
- 任意尺寸下都安全：区域为空或超出 buffer 时会被裁剪，不会 panic

### lazygit 之外

本库与 lazygit 不同的地方：

- 窗口之间的箭头、两侧带箭头的值和下拉列表，这几样 lazygit 都没有（它的列表是屏幕中央的菜单）
- 窗口名称可以放到右上角，把边框左端留给程序自己绘制的内容
- 焦点键和名称之间是一个空格（`[1] Files`），lazygit 在两者之间画的是边框（`[1]─Files`）
- 文本框用 `<` 和 `>` 标出被截断的一侧，与 readline 相同
- 消息弹窗可以占满屏幕的高度，lazygit 最多占四分之三
- 来自别处的文本会先处理成可以安全绘制的形式（见 [SECURITY.md](../SECURITY.md)）

## 安全审计

[![review](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flutianyu2001%2Flazyui-ratatui%2Fbadges%2Freview.json)](../audit/review)
[![deny](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flutianyu2001%2Flazyui-ratatui%2Fbadges%2Fdeny.json)](https://github.com/lutianyu2001/lazyui-ratatui/actions/workflows/advisories.yml)
[![vet](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flutianyu2001%2Flazyui-ratatui%2Fbadges%2Fvet.json)](../audit/vet)
[![geiger](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flutianyu2001%2Flazyui-ratatui%2Fbadges%2Fgeiger.json)](../audit/geiger)
[![miri](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flutianyu2001%2Flazyui-ratatui%2Fbadges%2Fmiri.json)](../audit/miri)
[![coverage](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flutianyu2001%2Flazyui-ratatui%2Fbadges%2Fcoverage.json)](../audit/coverage)
[![kani](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flutianyu2001%2Flazyui-ratatui%2Fbadges%2Fkani.json)](../audit/kani)
[![fuzz](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flutianyu2001%2Flazyui-ratatui%2Fbadges%2Ffuzz.json)](../audit/fuzz)

本次审计由项目维护者完成，不属于第三方审计，也不保证本 crate 没有缺陷。审计覆盖下文所列提交中 `Cargo.lock` 里的版本。

本 crate 只绘制文本，不启动任何进程，也不打开任何文件或套接字。因此，本次审计关注两个问题：控制程序所绘制文本的人能用这些文本做什么，以及在终端本不该出现的尺寸下会发生什么。

| 审计 | 工作内容 | 结果 |
|---|---|---|
| 威胁模型 | 来自他人的文本：终端转义序列、文字重排、文本超出窗口、超长文本；以及越界的尺寸和光标 | 发现并修复 7 个问题；剩余问题见下文 |
| `unsafe` 代码 | 本 crate 禁止使用；检查每个包含 `unsafe`、C、C++ 或汇编代码的文件是否都有最新的审查 | 没有此类文件，因此检查通过，没有需要审查的内容 |
| 依赖 | 运行时和构建时共 40 个 crate：使用 cargo-deny 检查来源、许可证和已知漏洞，使用 cargo-vet 检查审计记录 | 没有安全公告；全部 82 个 crate 中，27 个由他人审计，55 个由维护者豁免 |
| Miri | 在全部四个模块的 27 个单元测试中，对 26 个检查是否存在未定义行为；剩下的一个测试针对超长文本，需运行数小时，曾通过一次 | 未发现 |
| 模糊测试 | 4 个目标：文本宽度、输入框布局、绘制到缓冲区中的输入框、绘制到缓冲区中的窗口和箭头；每个目标在工作站上运行一小时，在每次发布时于 GitHub Actions 上运行四小时，并检查每个目标必须绘制的内容 | 每个目标在一小时内运行 7800 万次（2026-11-02），没有失败 |
| Kani 证明 | 针对布局运算的 7 个证明，对整数的每个取值都成立，整数不设边界 | 7 个全部通过 |
| 分支覆盖率 | 对全部四个模块运行测试 | 覆盖 90 个分支中的 86 个；其余 4 个是测试自身断言失败的一侧 |
| 审查 | 代码、威胁模型和审计自身的工具均与编写工作分开审查，并在相同输入上对比新旧代码 | 发现的问题已修复，或已列在 SECURITY.md 中 |

以下证明均不限制整数的取值范围，于 2026-11-02 在提交 `9470670` 上使用 Kani 0.68.0 运行：

| 证明 | 成立的性质 | 耗时（秒） | 峰值内存（MiB） |
|---|---|---|---|
| `a_text_on_the_border_leaves_the_corners_alone` | 名称或注释恰好占据自身宽度，两侧各保留一个 `─` 和一个边角 | <1 | 22 |
| `an_arrow_stays_on_the_screen` | 箭头的每一行都在屏幕内 | <1 | 26 |
| `an_arrow_joins_the_borders_of_both_windows` | 箭头从上方窗口的下边框延伸到下方窗口的上边框，并避开两者的边角 | <1 | 46 |
| `an_arrow_is_drawn_when_nothing_stops_it` | 当两条边框都位于屏幕内并避开各自的边角时，箭头会被绘制 | 1 | 43 |
| `the_cursor_goes_on_the_field` | 无论光标位于哪一列，它都在输入框内 | <1 | 22 |
| `a_scrolled_field_uses_its_cells_exactly` | 标记和文本的宽度之和等于输入框宽度 | <1 | 22 |
| `a_scrolled_cursor_keeps_off_the_markers` | 滚动后的光标绝不会落在标记上，且光标下方的内容在右侧标记之前放得下 | 18 | 22 |

这些结果能说明什么，不能说明什么：

- Rust 排除了本 crate 中的内存错误，但不能排除逻辑错误，后者要靠测试、模糊测试和证明。
- 依赖中的 `unsafe` 代码不在本 crate 的控制范围内。这些代码统计在 [SUPPLY_CHAIN.md](../SUPPLY_CHAIN.md) 中，其安全性取决于上游作者和记录在案的审计。Ratatui 本身就在 55 个获豁免的 crate 之列，因此这里没有它的审计记录。
- 模糊测试只是对输入抽样，不能证明什么。这些证明只覆盖整数。文本要经过 Kani 无法处理的 Unicode 表，因此文本方面没有任何证明。
- `Field` 和 `Window` 会替换那些终端与 Ratatui 测量结果不同的文本，使其无法离开所在窗口。这项测量只在 tmux 3.4 上进行。在 400,000 条随机文本中，替换前有 140,589 条不一致，替换后没有。其他终端，以及程序用其他组件绘制、未经 `text::sanitize` 处理的文本，不在覆盖范围内，详见 [SECURITY.md](../SECURITY.md#known-remaining-risks)。
- `FieldView::shown` 和 `take_width` 会原样返回文本，包括控制字符。外观相似的文本也会按原样绘制。留给程序处理的完整清单见 [SECURITY.md](../SECURITY.md#what-the-crate-leaves-to-the-program)。

每项检查的结果都与代码一起提交在 `audit/<task>/` 中，SECURITY.md 说明了如何运行这些检查。上方的徽章显示每项结果对 `main` 上的代码是仍然成立（绿色）、不再成立（黄色），还是失败（红色）；标题下的 audit 徽章汇总这些结果，它旁边的 pins 徽章显示某个固定版本的工具或 action 是否需要更新。GitHub Actions 会在每次发布时运行这些检查；Kani 和 Miri 在耗时较短时也在其中，因为一处改动就可能让它们运行数小时。过时的审计不会阻碍发布。

## 前置要求

- Rust ≥1.88
- Ratatui 0.30

## 安装

### 从 crates.io 安装（推荐）

1. 把 crate 加进项目：

   ```bash
   cargo add lazyui-ratatui
   ```

   或手动加到 `Cargo.toml`：

   ```toml
   [dependencies]
   lazyui-ratatui = "0.2"
   ```

### 从源码构建

1. 克隆仓库并构建：

   ```bash
   git clone https://github.com/lutianyu2001/lazyui-ratatui.git
   cd lazyui-ratatui
   cargo build --locked
   ```

2. 在项目的 `Cargo.toml` 里依赖本地的副本：

   ```toml
   [dependencies]
   lazyui-ratatui = { path = "<path/to/lazyui-ratatui>" }
   ```

## 用法

带文本框的焦点窗口：

```rust
use lazyui_ratatui::{Field, Window};
use ratatui::Frame;
use ratatui::layout::Rect;
use ratatui::style::{Color, Style};

/// A focused `[1] Search` window with a text field in it.
fn draw_search(frame: &mut Frame, area: Rect, text: &str, cursor: usize) {
    let window = Window::new().name("1", "Search").border_style(Style::new().fg(Color::Green));
    let inner = window.inner(area);
    frame.render_widget(window, area);
    let at = Field::new(text, cursor).render(inner, frame.buffer_mut());
    frame.set_cursor_position(at);
}
```

用箭头连接的两个窗口：

```rust
use lazyui_ratatui::{Window, arrow_down};
use ratatui::buffer::Buffer;
use ratatui::layout::Rect;
use ratatui::style::Style;
use ratatui::widgets::Widget;

let mut buf = Buffer::empty(Rect::new(0, 0, 20, 6));
let (upper, lower) = (Rect::new(0, 0, 20, 3), Rect::new(0, 3, 20, 3));
Window::new().name("1", "Address").render(upper, &mut buf);
Window::new().name("2", "Files").note("[2 marked]").render(lower, &mut buf);
arrow_down(&mut buf, 4, upper, lower, Style::new());
```

`Field::view` 只计算文本框的布局而不绘制，适合自行绘制文本的程序：

```rust
use lazyui_ratatui::Field;

// "0123456789" with the cursor at the end, in a field 6 cells wide.
let view = Field::view("0123456789", 10, 6);
assert!(view.left && !view.right);
assert_eq!((view.shown, view.cursor), ("6789", 5));
```

两个箭头之间的值，以及展开后与它连成一体的列表，列表的箭头落在原来左箭头的位置：

```rust
use lazyui_ratatui::{Choice, Dropdown};
use ratatui::buffer::Buffer;
use ratatui::layout::Rect;
use ratatui::widgets::Widget;

let screen = Rect::new(0, 0, 40, 10);
let mut buf = Buffer::empty(screen);
let control = Rect::new(4, 2, 30, 1);
// In the middle of eight cells, the longest value's width.
let choice = Choice::new("English").note("en").width(8);
// The arrows take clicks, each with the space beside it.
let (back, forward) = choice.arrows(control).expect("room for the arrows");
assert_eq!((back.x, forward.x), (4, 14));
choice.render(control, &mut buf);

let items = [("System", "auto"), ("English", "en"), ("简体中文", "zh-CN")];
let list = Dropdown::new(&items).chosen(1).cursor(1).head("English", "en", control.y);
let area = list.area(control, screen);
assert_eq!(area, Rect::new(1, 2, 23, 5));
list.render(area, &mut buf);
```

在控件处展开的选项列表。光标由程序自己保存和移动，列表负责给出自己的位置，以及一次点击落在哪个选项上：

```rust
use lazyui_ratatui::Dropdown;
use ratatui::buffer::Buffer;
use ratatui::layout::{Position, Rect};
use ratatui::widgets::Widget;

let screen = Rect::new(0, 0, 40, 10);
let mut buf = Buffer::empty(screen);
let items = [("System", "auto"), ("English", "en"), ("简体中文", "zh-CN")];
// English is in effect, the cursor is on the item after it.
let list = Dropdown::new(&items).chosen(1).cursor(2);
// Under the control in row 2, or above it where the screen ends too soon.
let area = list.area(Rect::new(4, 2, 12, 1), screen);
assert_eq!(area, Rect::new(4, 3, 23, 5));
// A click on the list's second row is on English.
assert_eq!(list.item_at(area, Position::new(8, 5)), Some(1));
list.render(area, &mut buf);
```

带建议列表的输入框。文本、两个光标和焦点由程序自己保存；输入框负责给出两个窗口的位置、终端光标的位置，以及一次点击落在哪条建议上：

```rust
use lazyui_ratatui::Prompt;
use ratatui::buffer::Buffer;
use ratatui::layout::{Position, Rect};
use ratatui::widgets::Widget;

let screen = Rect::new(0, 0, 40, 12);
let mut buf = Buffer::empty(screen);
let branches = ["master", "alpha", "beta", "delta", "gamma", "eta"];
// "al" typed, the cursor after it; the suggestions have the focus, on alpha.
let prompt = Prompt::new("New branch name", "al", 2)
    .suggestions("Suggestions", &branches)
    .selected(1)
    .focus_suggestions(true)
    .rows(4);
let areas = prompt.areas(screen);
// The same left and right edges, the suggestions right under the text.
assert_eq!(areas.input, Rect::new(1, 2, 38, 3));
assert_eq!(areas.suggestions, Rect::new(1, 5, 38, 6));
// A click on the third row of suggestions is on beta.
assert_eq!(prompt.suggestion_at(screen, Position::new(8, 8)), Some(2));
// No terminal cursor while the suggestions have the focus; in the text otherwise.
assert_eq!(prompt.cursor_at(screen), None);
let typing = prompt.clone().focus_suggestions(false);
assert_eq!(typing.cursor_at(screen), Some(Position::new(4, 3)));
prompt.render(screen, &mut buf);
```

屏幕中央的消息，可用作欢迎页或确认提示：

```rust
use lazyui_ratatui::Message;
use ratatui::buffer::Buffer;
use ratatui::layout::Rect;
use ratatui::style::{Color, Style};
use ratatui::widgets::Widget;

let screen = Rect::new(0, 0, 40, 10);
let mut buf = Buffer::empty(screen);
let message = Message::new("Delete this branch?\nIt is not merged.")
    .title("Confirm")
    .border_style(Style::new().fg(Color::Green));
// As wide as its longest line and as high as its lines, with the border.
assert_eq!(message.area(screen), Rect::new(9, 3, 21, 4));
// All of the text is shown: nothing to scroll.
assert_eq!(message.overflow(screen), 0);
message.render(screen, &mut buf);
```

## API

| 项 | 说明 |
|------|-------------|
| `Window` | 圆角窗口；`name(key, name)`、`name_side(side)`、`note(text)`、`border_style(style)`、`inner(area)` |
| `Side` | 窗口名称所在的上方角落：`Left`（默认，与 lazygit 一致）或 `Right` |
| `arrow_down` | 在第 `x` 列从一个窗口向下画 `┬` / `│` / `▼` 到下一个窗口；`x` 不在两个边框上时什么都不画 |
| `Field` | 单行文本框；`new(text, cursor)` 的光标是字符索引，`render(area, buf)` 返回终端光标应在的位置 |
| `FieldView` | `Field::view(text, cursor, width)` 的返回值：可见文本、两侧标记和光标所在列 |
| `Choice` | 两个箭头之间的值；`new(name)`、`note(text)`、`width(cells)` 是箭头之间的格数、`style(style)`、`note_style(style)`；`arrows(area)` 给出箭头的位置，用于点击 |
| `Dropdown` | 控件处的选项列表；`new(items)` 接收名称和注释，`chosen(item)`、`cursor(item)`、`head(name, note, row)` 让它在那一行与控件连成一体、`border_style(style)`、`highlight_style(style)`；`area(anchor, screen)` 给出列表的位置，`item_at(area, position)` 给出点击落在哪个选项上，`text_columns(area)` 给出名称和注释各从哪一列开始 |
| `Prompt` | 屏幕中央的输入框，下方带建议列表；`new(title, text, cursor)` 的光标是字符索引，`suggestions(title, items)`、`selected(item)`、`focus_suggestions(bool)`、`border_style(style)`、`focus_style(style)`、`highlight_style(style)`、`width(cells)`、`rows(rows)`、`gap(rows)`；`areas(screen)` 给出两个窗口的位置，`cursor_at(screen)` 给出终端光标应在的位置，`suggestion_at(screen, position)` 给出点击落在哪条建议上 |
| `PromptAreas` | `Prompt::areas` 的返回值：`input` 和 `suggestions` 两个窗口 |
| `Message` | 屏幕中央的窗口，里面是自动换行的文本；`new(text)`、`title(text)`、`border_style(style)`、`style(style)`、`width(cells)`、`scroll(row)`；`area(screen)` 给出窗口的位置，`overflow(screen)` 给出放不下的文本行数 |
| `text::width` | 字符串在 `Buffer` 里占的格数 |
| `text::take_width` | 字符串能放进指定格数的最长前缀 |
| `text::grapheme_width` | 单个字素簇占的格数；控制字符为 0，因为 Ratatui 会跳过它们 |
| `text::sanitize` | 终端能按预期宽度绘制的文本，占的格数不变；用于其他组件要画的文本 |

完整文档见 [docs.rs](https://docs.rs/lazyui-ratatui)。

## 测试

```bash
cargo test
cargo clippy --all-targets
```

README 里的示例和 crate 文档里的一样，作为 doctest 编译并运行。

crate 禁止 `unsafe` 代码，Clippy 拒绝没有写明如何处理溢出的算术。`tests/no_panic.rs` 用
[proptest](https://crates.io/crates/proptest) 把随机文本画进随机的区域和缓冲区（其中一些
紧挨 `u16::MAX`），检查没有 panic、也没有画到区域之外。设置 `PROPTEST_CASES` 可以跑比默认
256 个更多的用例。

## 兼容性

测试环境：

- Ubuntu 24.04.4 LTS
  - Rust 1.99.1
  - [Ratatui](https://ratatui.rs) 0.30.2

## 免责声明

This project is not affiliated with, endorsed by, or sponsored by lazygit or its maintainers. "lazygit" refers to the software developed by Jesse Duffield (https://github.com/jesseduffield/lazygit) and is referenced here solely for descriptive purposes.

This project is not affiliated with, endorsed by, or sponsored by Ratatui or its maintainers. "Ratatui" refers to the software developed by The Ratatui Developers (https://github.com/ratatui/ratatui) and is referenced here solely for descriptive purposes.

## 许可证

Copyright 2026 Tianyu (Sky) Lu

The entire repository is licensed under the Apache License, Version 2.0 
(the "License"); you may not use any file in this repository except in 
compliance with the License. You may obtain a copy of the License at

```plaintext
http://www.apache.org/licenses/LICENSE-2.0
```

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

## 作者

Tianyu (Sky) Lu

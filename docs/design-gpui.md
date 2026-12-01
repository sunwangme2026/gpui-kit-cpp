# gpui 设计文档（C++ 移植版）

面向"要在这个仓库里写程序"的读者：先说清楚它是什么、怎么构建，再讲基础设施和程序骨架，
最后用 27 个真实示例逐个说明每个示例在演示什么、对应哪些 API。

Rust 原件是 [zed-industries/zed](https://github.com/zed-industries/zed) 的 `crates/gpui`。
本仓库是 longbridge/gpui-kit 的 C++ 移植，`src/gpui` 就是 gpui 这一层。

---

## 1. 分层与目录

```
app（examples/）
  └── ui   (src/ui)   主题化组件库 component::*，kit 的 crates/ui
        └── base (src/base)  无样式原语：plot、text、animation、motion、sankey、theme
              └── gpui (src/gpui)  App / Window / Entity / El 树 / 布局 / 绘制 / 输入
                    └── base.h  SumatraPDF 的底座：Str、Vec、Arena、fmt、几何、颜色
```

依赖方向是**单向**的，`src/gpui` 里不出现 `component::`，也不 include `ui/` 头；这条规则由
`cmd/update-dist.ts` 的 `checkBelowUi()` 在构建期强制（`src/gpui`、`src/sys`、`src/base`
里出现 `#include "ui/..."` 或代码里的 `component::` 就直接失败）。

| 目录 | 内容 |
|---|---|
| `src/base.h/.cpp` | `Str`、`Vec<T>`、`Arena`、`StrBuilder`、`fmt()`、`Point/Size/Bounds/Edges`、`Rgba` |
| `src/gpui/` | `gpui.h`（约 1 万行声明）、`gpui.cpp`（元素树与布局）、`scene.*`、`paint*`、`window_*`、`keymap.*`、`svg.*` 等 |
| `src/base/` | 无样式但比 gpui 更"高"的原语：`plot.h`（刻度/比例尺）、`text.h`（TextView）、`animation.h`、`motion.h` |
| `src/ui/` | 主题组件：`button.h`、`input.h`、`table.h`、`chart.h`、`dock.h`… |
| `examples/` | 示例；`examples/gpui/` 是只用 gpui 的例子，`examples/story/` 是组件画廊 |

---

## 2. 构建与运行

### 2.1 一个脚本管所有平台

```sh
bun cmd/build.ts                        # 列出可构建目标
bun cmd/build.ts -rel hello_world       # 发布版，产物 out/rel/hello_world.exe
bun cmd/build.ts -dbg -all              # 调试版，全部示例
bun cmd/build.ts -rel gpui/hello_world  # 子目录示例：out/rel/gpui/hello_world.exe
bun cmd/build.ts -clang -rel story      # clang-cl（Windows）
bun cmd/build.ts -wasm system_monitor   # wasm
bun cmd/run.ts -dbg hello_world         # 构建并运行
bun cmd/test.ts -rel                    # 测试（586k+ 断言）
bun cmd/build-no-amalgam.ts -rel        # 每个 .cpp 单独编译，查头文件依赖
```

目标名在 `cmd/build.ts` 里注册：

```ts
export const simpleExamples = [
  "hello_world",
  "gpui/hello_world",   // 子目录：examples/gpui/hello_world.cpp
  ...
];
```

### 2.2 amalgam：一个 .cpp 编全部

默认构建不是逐文件编译，而是先把整个 `src/` 拼成一个翻译单元：

```
cmd/update-dist.ts
   ├── .work/gpui.h    所有公共头拼接（带 #line 标记）
   └── .work/gpui.cpp  所有源文件拼接
```

好处是编译快、链接简单；代价是"没被 include 的头也能编过"，所以有两个对冲手段：

- `bun cmd/build-no-amalgam.ts -rel`：每个源文件单独编译，专治头文件漏 include
- CI 里对 `src/gpui`、`src/base` 做"不得向上依赖"的静态检查

发布物另有一份：`bun cmd/update-dist.ts` 会把 `gpui.h`/`gpui.cpp` 与各独立 crate 的
`extras/` 对写好，推到 `gpui-kit-cpp-dist` 仓库。日常构建碰的是 `.work/`，不要手改。

### 2.3 编译期开关

| 开关 | 作用 |
|---|---|
| `/MT` `/O2` `/OPT:REF /OPT:ICF` | 静态 CRT、发布优化、去重 |
| `/W4 /WX`（MSVC）、`-Wall -Wextra -Werror`（clang/gcc） | 警告即错误，不许加 suppression |
| `GPUI_OS_WINDOWS/LINUX/MAC/IOS/ANDROID/WASM` | `base.h` 里恰好一个为 1；源码里**不许**用 `#if` 切 OS，改用文件后缀（`_win.cpp`、`_linux.cpp`、`_posix.cpp`…） |
| `GPUI_INCLUDE_PRIVATE_API` | 默认 0；`gpui.cpp` 与内部测试自己置 1，才看得到私有头 |
| `GPUI_PAINT_IN_TREE` | 1 表示用树内绘制的后端；iOS/Android 由宿主适配器提供 `Paint.h`，为 0 |

---

## 3. 基础设施

### 3.1 base：字符串、容器、内存

没有 STL 容器：`std::string`、`vector`、`map` 都不许用。取而代之：

```cpp
Str s = StrL("hello");                 // 字面量
Str d = StrDup(a, Str(fmt("%d", 7)));  // 进 arena 的堆字符串
TempStr t = fmt("%.1f%%", 12.5f);      // 临时 arena，不要 free
Vec<int> v = {};  VecAppend(v, 1);     // POD 专用，len(v) 取长度
Arena* a = GetTempArena();             // 每帧的临时 arena
```

要点：
- `len(s)` / `len(v)` 取长度，**不要**读 `.len` 字段
- 帧内数据放 arena，不要跨帧持有；跨帧用 `StrDup`/`StrFree`
- 几何类型 `Point`、`Size`、`Bounds`、`Edges`，单位是 DIP（float）

### 3.2 元素树：每帧重建

gpui 不做增量 DOM，而是**每帧重建整棵 `El` 树**，布局与绘制都对着这棵树做：

```cpp
struct El {
    ElKind kind;          // Div / Text / Canvas / Progress / Icon / Image …
    Style style;          // 样式（见 3.3）
    El* first, *last, *next;  // 兄弟/子链表
    El* parent;
    float x, y, w, h;     // 布局结果，由 LayoutEl 写回
    uint32_t id;          // 命中测试用的身份（不是指针）
    ElLifecycle* lifecycle;  // prepareStyle / afterLayout / afterPaint / user
    ...
};
```

元素由工厂函数造，全部落在 `cx->a`（当前帧 arena）：

```cpp
Div(cx->a)                 // 盒元素
TextEl(cx->a, StrL("hi"))  // 文本元素
CanvasEl(cx->a, &Paint, data) // 画布，回调里自己画
```

`Arena` 每帧重置，所以"上一帧的 `El*`"永远不会被持有——这正是 gpui 不需要 GC/refcount 的原因。

### 3.3 样式：`Style` 与链式 setter

`Style` 是 POD 聚合体，字段覆盖 flex 布局、间距、边框、圆角、阴影、文字、网格、变换等。
写的时候不直接碰它，用链式方法：

```cpp
Div(cx->a)
    ->FlexCol()->SizeFull()->Pad(16)->Gap(8)
    ->ItemsCenter()->JustifyCenter()
    ->Bg(Background{RgbaHex(0x1e1e2e)})
    ->Fg(RgbaHex(0xe0e0e0))->Font(14)
    ->Radius(8)->Border(1, RgbaHex(0x333333))
    ->Child(...);
```

常用一组：

| 类别 | 方法 |
|---|---|
| 布局 | `FlexRow/FlexCol`、`W/H/SizeFull`、`Flex1`、`Grow`、`ItemsCenter`、`JustifyCenter`、`Pad/PadX/PadY`、`Gap`、`Absolute` |
| 外观 | `Bg`、`Fg`、`Border(w,c)`、`Radius`、`Shadows`、`Clip`、`Dashed` |
| 文本 | `Font(px)`、`LineHeight`、`TextCenter/TextRight`、`Underline`、`Wrap` |
| 交互 | `HoverBg/HoverFg`、`ActiveBg`、`Cursor`、`OnClick/OnHover/OnMouseDown/OnMouseMove/OnScrollWheel`、`OnDragMove` |
| 滚动 | `ScrollY(offset)`、`ScrollX(offset)` + `ScrollableMask`（滚动是"偏移驱动"，不是 CSS overflow） |

`Flex1()` 是 Rust 的 `.flex_1()`：grow 1、shrink 1、basis 0；`Grow(f)` 只改 grow。

### 3.4 布局：taffy

`src/taffy/` 是 taffy 的完整移植（flex、grid、block、float）。`LayoutEl()` 把 `gpui::Style`
翻译成 `taffy::Style`，调 `ComputeLayoutWithMeasure`，再把盒子写回 `El`。

- 文本/图标/图片/进度条是"测量叶子"：先量内容，再布局
- 每帧按**位置**复用上一帧的 taffy 树（`LayoutCache`），只有样式或测量结果变了才重排
- 出问题先试 `__layout_reuse=off`（或 `GPUI_LAYOUT_REUSE=off`）关掉复用

### 3.5 绘制：scene + backend

```
El 树 ──paint──▶ PaintCtx ──录制──▶ scene（平坦图元 + 遮罩/图层 + 哈希）
                                        │
                          下一帧比较哈希，没变就跳过
                                        ▼
                               paint_win.cpp  (Direct2D/D3D11)
                               paint_linux.cpp(cairo/Pango)
                               paint_mac.cpp  (Core Graphics/Core Text)
                               paint_wasm.cpp (Canvas2D/WebGL)
```

自己画东西用 canvas 元素：

```cpp
static void Paint(PaintCtx* ctx, El* e, void* data) {
    CanvasFillRect(ctx, e->x, e->y, e->w, e->h, RgbaHex(0x3355ff));
    CanvasLine(ctx, e->x, e->y, e->x + e->w, e->y + e->h, 1.f, RgbaHex(0xffffff));
}
...
->Child(CanvasEl(cx->a, &Paint, nullptr)->Flex1()->WFull());
```

路径绘制（`PathNew`/`PathMoveTo`/`PathStrokeStyled` 等）在 `gpui/paint.h`，属**私有头**：
amalgam 构建的示例 include 不到；非 amalgam 构建可以。

### 3.6 状态：Entity、Ctx、订阅

```cpp
struct Counter { int n = 0;
    static El* Render(Counter* self, Ctx* cx);          // 视图
    static void OnClick(Counter* self, Ctx* cx, const ClickEvent*);
};

App* app = AppNew();
Entity<Counter> counter = EntityNew<Counter>(app);       // 需要 Render 的视图
Entity<Counter> model   = EntityNewState<Counter>(app);  // 无 Render 的状态
```

`Entity<T>` 是**带世代号的句柄**（不是引用计数指针）：

```cpp
T* Get(App*) / Get(Ctx*)   // 实体已被回收时返回 null，必须判空
```

`Ctx` 是 `{app, win, a, self}`：`cx->a` 是帧 arena，`cx->self` 是"谁在听事件"。

事件与通知：

```cpp
Listen(cx, &T::OnClick)          // 监听器挂在当前元素上
Listen(cx, &T::OnClick, arg)     // 带一个 int64 捕获值
Notify(cx)                        // 状态变了：重绘 + 跑 observers
SubscribeTo(app, emitter, sub, &Sub::OnChange)  // 实体间订阅（需 EventEmitter 特化）
Emit(cx, emitter, &ev)            // 同步派发
```

`El::Click(id)` 只是命中测试身份；真正的事件绑定在元素上，视图不需要维护"事件分发 switch"。

### 3.7 窗口、App 与主循环

```cpp
int GpuiMain(int argc, char** argv) {   // 平台入口由运行时提供
    App* app = AppNew();
    return AppRunView(StrL("title"), 800, 600, EntityNew<MyView>(app).id, app, WinOpts{});
}
```

一帧的流程：

```
AppRun → 取输入事件 → 派发给 Listener（焦点/命中）→ Render 重建 El 树
      → LayoutEl（taffy）→ PaintEl（录制 scene）→ 后端绘制 → arena 重置
```

多窗口用 `WindowOpenView`；`AppRunView` 只是单窗口简写。
计时器：`WindowSetTimeout(win, ms, Listener)`、`WindowSetInterval`，句柄可取消。
动画：`AppRequestAnim(win)` 让下一帧继续；`animation.h`/`motion.h` 提供时长与弹簧。

---

## 4. 基本程序构成

最小可用程序只有三块：

```cpp
#include "gpui.h"
using namespace gpui;

struct Hello {                                    // 1) 视图：状态 + 静态 Render
    static El* Render(Hello*, Ctx* cx) {
        return Div(cx->a)->SizeFull()->ItemsCenter()->JustifyCenter()
            ->Child(TextEl(cx->a, StrL("Hello")));
    }
};

int GpuiMain(int argc, char** argv) {             // 2) 入口：建 App、开窗口
    (void)argc; (void)argv;
    App* app = AppNew();
    return AppRunView(StrL("hello"), 400, 300, EntityNew<Hello>(app).id, app, WinOpts{});
}
```

3) 构建：`bun cmd/build.ts -rel hello_world` —— 这就是 `examples/gpui/hello_world.cpp` 的骨架。

有状态时，状态放在结构体字段里，改完 `Notify(cx)`：

```cpp
struct Clicker { int n = 0;
    static void OnClick(Clicker* self, Ctx* cx, const ClickEvent*) {
        self->n++; Notify(cx);
    }
    static El* Render(Clicker* self, Ctx* cx) {
        return Div(cx->a)->SizeFull()->ItemsCenter()->JustifyCenter()
            ->Child(Div(cx->a)
                ->Pad(12)->Radius(6)
                ->Bg(Background{RgbaHex(0x2d2d2d)})
                ->OnClick(Listen(cx, &Clicker::OnClick))
                ->Child(TextEl(cx->a, Str(fmt("clicked %d", self->n)))));
    }
};
```

---

## 5. 怎么写：几个固定套路

| 要做的事 | 写法 |
|---|---|
| 排一行/一列 | `Div(cx->a)->FlexRow()/->FlexCol()->Gap(8)` |
| 占满剩余空间 | `->Flex1()`（不是 `Grow(1)`） |
| 点击 | `->OnClick(Listen(cx, &T::OnClick))`，handler `static void OnClick(T*, Ctx*, const ClickEvent*)` |
| 悬停/按下样式 | `->HoverBg(...)->ActiveBg(...)` |
| 输入框 | 用 kit 的 `component::Input::New(cx, id, state)`（gpui 层只有文本元素） |
| 自己画 | `CanvasEl(cx->a, &Paint, data)`，`PaintCtx` 里用 `Canvas*` 系列 |
| 滚动 | 维护一个 `float scrollY`，`->ScrollY(scrollY)` + `OnScrollWheel` 改它 + `Notify` |
| 动画 | 状态 + `AppRequestAnim(win)`；或用 `animation.h` 的 `Animation::New(ms)` |
| 定时器 | `WindowSetTimeout(cx->win, 16, Listen(...))` |
| 键盘 | `WindowOnKey(cx->win, Listen(...))`；焦点用 `TrackFocus`/`FocusHandle` |
| 文本选择 | base 的 `TextViewState`（`src/base/text.h`），kit 再包一层样式 |

---

## 6. 示例逐个

全部在 `examples/gpui/`，构建名是 `gpui/<文件名>`。按主题分组，每个说明"它在教什么"。

### 6.1 最小骨架

**hello_world** — 500×500 深灰盒子、蓝边框、白字、六个虚线边框色块。
教：`Div` 链、`FlexCol`、`ItemsCenter/JustifyCenter`、`Bg/Fg/Border/Radius/Dashed/Shadows`、`TextEl`。

```cpp
Div(cx->a)->FlexCol()->Gap(12)->W(500)->H(500)
   ->JustifyCenter()->ItemsCenter()
   ->Border(1, RgbaHex(0x0000ff))
   ->Bg(Background{RgbaHex(0x505050)})
   ->Child(TextEl(cx->a, StrL("Hello, World!")))
   ->Child(/* 六个 W(32)->H(32)->Radius(6)->Dashed() 的色块 */);
```

**tree** — 递归嵌套 50 层盒子（`GPUI_TREE_DEPTH` 可调）。
教：元素树是普通的 C++ 递归，深度即成本；也是布局压力测试。

**active_state_bug** — 一个按钮的 hover/active 背景。
教：`HoverBg`/`ActiveBg` 这组伪状态样式；颜色来自 Zed 暗色主题的 HSLA 换算。

### 6.2 实体与状态

**ownership_post** — 无窗口；一个实体订阅另一个实体，改完立刻断言"订阅者已经看到事件"（退出码 0）。
教：`EntityNewState`、`SubscribeTo`、`Emit` 的**同步**语义；`EventEmitter<T,E>` 特化。

**on_window_close_quit** — 关窗时退出应用。
教：窗口生命周期回调与 `AppQuit`。

### 6.3 绘制

**painting** — 色块、闪电/星形/正弦曲线路径、饼图，右上角四个按钮（Dashed/Scribble/Grid/Clear）。
教：`CanvasEl` + `Path*` 系列（`PathNew`/`MoveTo`/`LineTo`/`CubicTo`/`Close`）、虚线、渐变、鼠标拖动绘制。

**pattern** — 用 canvas 画重复图案。
教：同一 canvas 回调里循环生成几何，`Path` 复用与释放。

**gradient** — 线性渐变的色标与角度。
教：`BackgroundLinear(angle, ColorStopAt(c, pct), ...)`；渐变填充与描边（`PathFillGradient`）。

**shadow** — 各方向的阴影、不同模糊/扩散。
教：`BoxShadow{x,y,blur,spread,color,inset}` 与 `Shadows(&arr, n)`。

**opacity** — 透明度动画与背景混合。
教：`BackgroundOpacity`、随时间变化的透明度值 + `Notify`。

**animation** — 时间驱动的属性动画。
教：`Animation::New(ms).repeat()`、按帧更新、`AppRequestAnim`。

### 6.4 布局

**grid_layout** — CSS Grid 的行列与跨格。
教：`Style` 的 `gridColumns/gridRows/gridColumnStart...`（`GridTemplate`/`GridLine`），taffy 的 grid 实现。

**scrollable** — 竖向 5000px 内容 + 横向容器。
教：`ScrollY/ScrollX` + `OnScrollWheel` + `Clip`；滚动是状态而非 CSS。

**uniform_list** — 等高层级的虚拟列表。
教：只构建可见行，行高固定；列表滚动的标准做法。

**list_example** — 可变高列表。
教：普通 `ScrollY` 容器 + 逐行构建的取舍。

**text_layout** — 居左/中/右、下划线、删除线、不换行、溢出裁剪、富文本 run。
教：`TextCenter/TextRight/Underline`、`Style` 的文本字段、多 run 文本。

**text_wrapper** — 换行与测量。
教：`Wrap`、测量叶子如何影响布局。

### 6.5 交互与浮层

**focus_visible** — 键盘焦点环。
教：`FocusHandle`/`TrackFocus`/`FocusRing`；焦点来自点击还是 Tab 的差别。

**tab_stop** — Tab 键在多个控件间跳转的顺序。
教：`TabStop`、焦点陷阱（`FocusTrap`）。

**drag_drop** — 拖动色块到目标框。
教：`OnDragMove`、拖拽 payload 与落点判定。

**anchor** — 元素相对锚点定位（上下左右、四角）。
教：`AnchorCorner`、`Deferred()` 浮层、`Popover` 的定位基础。

**popover** — 点按钮弹浮层。
教：`Popover(...)`、点击外部关闭、`Deferred` 的延迟渲染。

**mouse_pressure** — 触控笔/触摸的压力阶段。
教：`OnMousePressure` 与 `MousePressureEvent`。

**tab_stop / focus_visible / mouse_pressure** 三者常与 kit 的输入组件配合。

### 6.6 窗口

**window** — 窗口属性（标题、尺寸、装饰、透明）。
教：`WinOpts` 各字段、`Window*` 的查询接口。

**window_movable** — 自定义标题栏拖动窗口。
教：`AppDrag` / `StartMoveDrag`，以及"可移动"窗口的判定。

**window_positioning** — 多显示器上按屏幕区域摆窗口。
教：`Displays`（work area/id/scale）、坐标换算。

**set_menus** — 应用菜单栏（macOS 顶部/Windows 窗口菜单）。
教：`MenuDef`/`MenuRow`、菜单项动作、勾选/禁用/子菜单。

### 6.7 只读速查

| 示例 | 关键 API |
|---|---|
| hello_world | `Div`、`Bg`、`Border`、`TextEl` |
| tree | 递归构造、`Pad` |
| active_state_bug | `HoverBg`、`ActiveBg` |
| ownership_post | `EntityNewState`、`SubscribeTo`、`Emit` |
| painting/pattern | `CanvasEl`、`Path*` |
| gradient/shadow/opacity | `BackgroundLinear`、`Shadows`、`BackgroundOpacity` |
| animation | `Animation`、`AppRequestAnim` |
| grid_layout | `GridTemplate`、`GridLine` |
| scrollable/uniform_list/list_example | `ScrollY`、`ScrollableMask` |
| text_layout/text_wrapper | `TextCenter`、`Underline`、`Wrap` |
| focus_visible/tab_stop | `FocusHandle`、`TabStop` |
| drag_drop/popover/anchor/mouse_pressure | 拖放、浮层、锚点、压力事件 |
| window/window_movable/window_positioning/set_menus | 窗口与菜单 |

---

## 7. 调试与工具

| 手段 | 用途 |
|---|---|
| `GPUI_FRAME_BENCH=<n>` | 画 n 帧并报告 build/layout/paint 耗时与布局缓存命中 |
| `__scene=off` | 关掉 scene 复用，排查"画面不刷新" |
| `__layout_reuse=off` | 关掉布局复用，排查"布局没更新" |
| `bun cmd/shot.ts <example> out.png` | 截图（`-click=X,Y`、`-hover`、`-wheel`、`-key`） |
| `bun cmd/imgdiff.ts a.png b.png` | 对比截图，CI 用它做像素回归 |
| `bun cmd/test.ts -rel` | 单元测试；窗口驱动的测试用 `src/gpui/test_app.h` |
| `bun cmd/build-no-amalgam.ts -rel` | 抓"只在 amalgam 里编得过"的头文件问题 |

---

## 8. 建议的阅读顺序

1. `examples/gpui/hello_world.cpp` — 骨架
2. `src/gpui/gpui.h` 里 `struct El`、`struct Style`、`Div()`、`AppRunView()` 的声明
3. `examples/gpui/tree.cpp`、`grid_layout.cpp` — 元素树与布局
4. `examples/gpui/painting.cpp` + `src/gpui/paint.h` — 绘制模型
5. `examples/gpui/scrollable.cpp` — 状态驱动的滚动
6. `src/gpui/gpui.cpp` 里 `LayoutEl`、`PaintEl`、`WindowDispatchInput` — 一帧到底发生了什么
7. 之后按需看 `keymap.*`、`scene.*`、`window_*.cpp`

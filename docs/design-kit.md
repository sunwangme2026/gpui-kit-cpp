# kit 设计文档（C++ 移植版的 component 层）

这里的 "kit" 指 longbridge/gpui-kit 的 `crates/ui`：**主题化的组件库**，C++ 里叫
`gpui::component`（通常写 `component::`）。它建立在 `src/base` 与 `src/gpui` 之上，
是"有样式、有设计系统"的那一层。


> 官方中文文档已抓到本地：docs/official/<控件>.md（80 页，来自 gpui-kit.com，
> CC BY 4.0，原样转载）。查“这个控件怎么用、有哪些变体”看那里；
> 查“C++ 里叫什么、签名是什么”看 docs/design-kit-components.md。

配套文档：`docs/design-gpui.md`（下层框架）、`docs/design-kit-components.md`
（66 个控件逐个说明：功能、真实签名、真实用法、所属画廊页）。

---

## 1. 它在哪一层

```
examples/        应用（hello_world、story 组件画廊、editor、system_monitor…）
    │  用 component::Button / Input / Table / Chart …
src/ui/          kit：主题 + 组件（button.h、input.h、table.h、chart.h…）
    │  只依赖 base 与 gpui，不反向被依赖
src/base/        无样式原语：plot（刻度/比例尺）、text（TextView）、animation、motion
src/gpui/        元素树、布局、绘制、输入、窗口
    │
src/base.h       Str / Vec / Arena / fmt / 几何 / Rgba
```

`src/ui` 的约定：

- 组件类型都在 `namespace gpui::component`
- 组件**自己不带主题默认值常量**，颜色/尺寸从 `Theme` 读（见 3.1）
- 组件构建函数接收 `Ctx*`，返回 builder，最后 `->IntoEl()` 得到 `El*`
- 状态型组件（Input、Table、Chart）把状态放在**调用者的实体里**，组件只持指针

---

## 2. 构建与运行

和 gpui 共用一套构建脚本，目标名不同：

```sh
bun cmd/build.ts -rel hello_world     # 最小 kit 应用（examples/hello_world.cpp）
bun cmd/build.ts -rel story           # 组件画廊：87 个页面文件
bun cmd/build.ts -rel showcase        # 更偏行为的展示
bun cmd/build.ts -rel system_monitor  # 图表 + 表格 + 标题栏的综合例子
bun cmd/build.ts -rel editor          # 编辑器（文本、diff、对话框）
bun cmd/build.ts -rel dock            # 停靠布局
bun cmd/build.ts -rel input           # 输入控件
bun cmd/run.ts -rel story             # 构建并运行
bun cmd/shot.ts story docs/story.png  # 截图
bun cmd/test.ts -rel                  # 单元测试（组件级）
```

`cmd/build.ts` 里分两类目标：

```ts
export const simpleExamples = [ "hello_world", "input", "table_in_scrollable", ... ];  // 单文件
const dirExamples = [ "story", "showcase", "dock", "editor", ... ];                  // 目录，多文件
```

`dirExamples` 的目录里所有 `.cpp` 一起编译；`examples/story/` 就是 87 个页面文件拼成的画廊。

---

## 3. 基础设施

### 3.1 主题：`Theme` 与 `ThemeNow`

`Theme`（`src/ui/theme.h`）是组件的唯一色彩/尺寸来源：

```cpp
const Theme& th = ThemeNow(cx->app);
Rgba bg   = th.background;
Rgba fg   = th.foreground;
Rgba muted= th.mutedFg;
Rgba line = th.border;
float r   = th.radius;        // 圆角
float rLg = th.radiusLg;
```

字段按语义分组：`background/foreground/border/mutedFg`、`inputBg/inputBorder`、
`ring/caret/selection`、`titleBar/statusBar/tabBar`、`tableBg/tableHead/tableRowBorder`…
`ThemeTokens` 是主题 JSON 解析出来的原始 token，`Theme` 是组件实际读的那份。

切主题：

```cpp
component::Init(app);
ThemeSet(app, ThemeMode::Light);   // 或 Dark
```

主题数据由 `cmd/gen-theme-data.ts` 从上游 JSON 生成表；主题注册表在 `ThemeRegistry`。

### 3.2 初始化：`component::Init`

任何 kit 应用的第一步：

```cpp
App* app = AppNew();
component::Init(app);              // 注册主题、全局状态、i18n、输入法、根视图…
ThemeSet(app, ThemeMode::Light);
return KitRunView(StrL("Hello"), 800, 600, EntityNew<MyView>(app).id, app, WinOpts{});
```

`Init` 做了：`ThemeRegistryInit`、`UiGlobalStateInit`、`BaseInit`、主题同步、滚动条外观、
输入法、根视图（`RootInit`）、日期/图表等模块的注册。**不调用它，组件拿不到主题。**

### 3.3 尺寸与图标

- `ui/sizing.h`：`UiSize`（XSmall/Small/Medium/Large/Custom(px)），组件统一用它表达大小
- `IconName`：图标是枚举（`IconName::Check`、`IconName::ChartPie`…），字节码编译进运行时，不需要资源目录
- `ui/i18n.h`：文案走 `Tr("Chart.open")` 这类 key，中英文由 locale 数据决定

### 3.4 全局状态与实体

kit 在 gpui 的 `Entity` 之上再加两类东西：

| 类型 | 用途 |
|---|---|
| `UiGlobalState` | 全局：主题、locale、剪贴板、焦点等 |
| `KeyedState<T>` / `WindowKeyedState` | 窗口级、按 key 复用的状态（如滚动位置、展开状态） |

组件内部需要状态的（表格选区、输入框光标）都放在调用者实体或 keyed state 里，
组件本身不 new/delete。

---

## 4. 组件的构成：Builder 模式

几乎每个组件都是"构造函数 + 一串 setter + `IntoEl()`"：

```cpp
component::Button* b = component::Button::New(cx, StrL("ok"))
    ->WithSize(UiSize::Size::Medium)
    ->Primary()                       // 变体：Primary/Ghost/Danger…
    ->Icon(IconName::Check)
    ->Label(StrL("Let's Go!"))
    ->Disabled(false)
    ->OnClick(Listen(cx, &MyView::OnGo));
El* el = b->IntoEl();                 // 变成一个普通 El，挂到树上
```

拆开看这一层做了什么：

1. `New(cx, id)` → 分配组件对象（`cx->a`），记下 `Ctx` 与 id
2. 链式 setter → 只是往结构体字段里写值（颜色、图标、状态）
3. `IntoEl()` → 用主题把字段翻译成 `Div`/`TextEl` 链，返回 `El*`

所以 kit 的组件**不是新的元素类型**，而是"生成 gpui 元素树的函数"。这也意味着：
gpui 里能做的样式，kit 组件都能通过 `.Refine(Style{...}, StyleField...)` 局部覆盖。

### 4.1 三种组件形态

| 形态 | 例子 | 说明 |
|---|---|---|
| 纯 Builder | `Label`、`Button`、`Badge`、`Avatar` | 无状态，`New → setter → IntoEl` |
| 受控组件 | `Input`、`Table`、`Chart` | 调用者持有状态对象，组件持有指针，改完 `Notify` |
| 容器/浮层 | `Dialog`、`Popover`、`Deferred`、`Dock` | 生成绝对定位/延迟渲染的子树 |

受控组件的典型：

```cpp
struct MyView { InputState state = {}; ... };

// Render 里
->Child(component::Input::New(cx, StrL("name"), &self->state)->IntoEl())
```

### 4.2 浮层与延迟渲染

对话框/浮层不挂在父元素内部，而是 `Deferred()`：本帧只登记，绘制阶段挂到窗口根上，
因此不会被祖先的 `Clip` 裁掉，也能盖在兄弟之上。

```cpp
root->Child(component::Dialog::New(cx)
    ->Title(StrL("Rename"))
    ->Child(component::Input::New(cx, StrL("in"), &self->name)->IntoEl())
    ->OnClose(Listen(cx, &MyView::OnDialogClose))
    ->IntoEl());
```

### 4.3 图表：`component::plot` + `ChartSeries`

图表是 kit 里最"重"的组件，但结构清晰：

```
component::AreaChart / LineChart / BarChart / CandlestickChart / RadarChart
    → ChartBuilder（->Stroke / ->Fill / ->Labels / ->Tooltip / ->Id …）
    → ChartEl：一个 gpui canvas + ChartSeries 数据
    → ui/chart_paint.cpp 里的 DrawChart 负责画轴、网格、柱、K线、雷达
    → ui/chart_hover.cpp 负责 hover 时的十字线/圆点/tooltip
```

用法：

```cpp
float ys[] = {3, 7, 2, 9, 5};
Str labels[] = {StrL("Mon"), StrL("Tue"), StrL("Wed"), StrL("Thu"), StrL("Fri")};
component::AreaChart::New(cx, ys, 5)
    ->Labels(labels)
    ->Stroke(th.tokens.chart1)
    ->IntoEl();
```

图表的**数据模型**（`ChartSeries`、`ChartKind`、`ChartStroke`）在 `src/base/plot.h`；
绘制和 hover 在 `src/ui/chart_paint.cpp`、`chart_hover.cpp` —— 这就是为什么 gpui 层
只有 `canvas()` 而没有 chart。

### 4.4 列表与表格的虚拟化

`component::Table`、`List`、`UniformList` 走同一套：只构建可见行。
行高固定的用 `UniformList`（按索引算偏移），行高可变的用 `List`（累计高度 + 二分）。
滚动位置、选区都在调用者的状态里，组件只负责画。

---

## 5. 怎么写一个 kit 页面

### 5.1 最小应用（`examples/hello_world.cpp`）

```cpp
#include "gpui.h"
using namespace gpui;

struct Example {
    static void OnGo(Example*, Ctx*, const ClickEvent*) { log(StrL("Clicked!")); }

    static El* Render(Example*, Ctx* cx) {
        const Theme& th = ThemeNow(cx->app);
        return Div(cx->a)
            ->FlexCol()->SizeFull()->Gap(8)
            ->ItemsCenter()->JustifyCenter()
            ->Bg(th.background)
            ->Child(component::Label::New(cx, StrL("Hello, World!"))
                        ->Font(16)->IntoEl()->Fg(th.foreground))
            ->Child(component::Button::New(cx, StrL("ok"))
                        ->Primary()
                        ->Icon(IconName::Check)
                        ->Label(StrL("Let's Go!"))
                        ->OnClick(Listen(cx, &Example::OnGo))
                        ->IntoEl());
    }
};

int GpuiMain(int argc, char** argv) {
    App* app = AppNew();
    component::Init(app);
    ThemeSet(app, ThemeMode::Light);
    return KitRunView(StrL("Hello World C++"), 800, 600,
                      EntityNew<Example>(app).id, app, WinOpts{});
}
```

四步：`AppNew` → `component::Init` → 选主题 → `KitRunView`。

### 5.2 一个带状态的页面（story 里的写法）

```cpp
struct ButtonStory {
    bool disabled = false, loading = false, selected = false;

    static El* Render(ButtonStory* self, Ctx* cx);

    static void OnOption(ButtonStory* self, Ctx* cx, const ClickEvent*,
                         int64_t act) {
        switch ((int)act) {
            case BtnActDisabled: self->disabled = !self->disabled; break;
            ...
        }
        Notify(cx);
    }
};
```

页面即实体，状态是字段，事件用 `Listen(cx, &T::OnOption, actionId)` 绑定，
改完 `Notify(cx)`。story 的每一页都这样，共 87 个。

### 5.3 常用配方

| 要做的事 | 写法 |
|---|---|
| 取主题色 | `const Theme& th = ThemeNow(cx->app);` 然后 `th.background`/`th.foreground` |
| 按钮 | `component::Button::New(cx, StrL("id"))->Label(...)->OnClick(...)->IntoEl()` |
| 图标按钮 | `->Icon(IconName::Check)` 或 `component::ButtonIcon::New(cx, IconName::X)` |
| 标签 | `component::Label::New(cx, StrL("text"))->Font(14)` |
| 输入框 | 调用者持有 `InputState`，`component::Input::New(cx, StrL("id"), &state)` |
| 对话框 | `component::Dialog::New(cx)->Title(...)->Child(...)->OnClose(...)` |
| 提示气泡 | `component::Tooltip::...` 或元素上 `->Tooltip(...)`（kit 封装的浮层） |
| 表格 | `component::Table::New(cx, &state)->Columns(...)->Rows(...)` |
| 图表 | `component::AreaChart::New(cx, ys, n)->Labels(...)->Stroke(...)` |
| 局部改样式 | `->Refine(Style{.radius = th.radiusLg}, StyleFieldRadius)` |
| 文案 | `Tr("Chart.open")`（i18n） |
| 切主题 | `ThemeSet(app, ThemeMode::Dark)`；组件下一帧自动跟着变 |

---

## 6. 示例逐个

### 6.1 kit 的独立示例（`examples/*.cpp`）

| 示例 | 演示什么 | 看什么 |
|---|---|---|
| **hello_world** | 最小 kit 应用 | `Init` + `Label` + `Button` + `KitRunView` |
| **input** | 输入框、选择区、光标、IME | `component::Input::New(cx, id, &state)`、`InputState` |
| **text_selection** / **touch_selection** | 文本选择与触摸选区 | `TextView` 与 `InputState` 的选区协作 |
| **table_in_scrollable** | 表格放进滚动容器 | `Table` + `ScrollY` 的组合 |
| **dialog_overlay** | 模态对话框与遮罩 | `Dialog`、`Deferred`、外部点击关闭 |
| **focus_trap** | 焦点陷阱 | `FocusTrap`（对话框内 Tab 不逃逸） |
| **link_tooltip** / **tooltip_top_edge** | 浮层定位（含贴边界翻转） | `Tooltip`/`Popover` 的锚点与边界处理 |
| **sidebar** | 侧边栏布局 | `Sidebar`、可折叠 |
| **window_title** | 自绘标题栏 | `TitleBar` + 窗口装饰 |
| **dock** | 可停靠面板 | `DockArea`、面板拖拽与分割 |
| **editor** | 文本编辑器 | `TextView`、`Diff`、`Dialog`、菜单、快捷键 |
| **input**/**large_text**/**text_max_lines** | 输入与文本布局的各种边界 | `Input`/`TextView` 的尺寸约束 |
| **markdown** / **rich_text** / **html** | 富文本与 Markdown/HTML 渲染 | `TextView`、`Highlighter`、`Markdown` 解析 |
| **webview** | 内嵌 WebView | `wry` 集成（Windows WebView2） |
| **speech** / **fps_monitor** / **system_monitor** | 平台能力与实时数据 | 语音识别、性能 HUD、图表 + 表格 |
| **motion** | 动画与弹簧 | kit 的 motion 封装（`base/motion.h`） |
| **story** | 组件画廊（87 页） | 见 6.2 |
| **showcase** | 组件行为展示 | 交互细节、边界状态 |

### 6.2 story：组件画廊

`examples/story/` 是 kit 的"活文档"：87 个 `.cpp`，每页一个组件或一组组件。
组织方式：

```cpp
// story.cpp：注册表 + 页面实体
static StoryPageNewFn gNew[StoryCount] = {};
void StoryRegister(int story, StoryPageNewFn create, StoryPageKeyFn onKey);

// 每页自己注册：
struct ButtonStory { ... static El* Render(ButtonStory*, Ctx*); };
// 页面文件末尾注册到 StoryRegister
```

页面清单（按 `cmd/story-parity.ts` 的顺序）覆盖：accordion、alert、avatar、badge、
breadcrumb、button、calendar、carousel、chart、checkbox、color_picker、combobox、
command、data_table、date_picker、description_list、dialog、diff、dock、dropdown、
editor、form、group_box、hover_card、icon、input、kbd、label、list、markdown、
menu、notification、otp_input、pagination、popover、progress、radio、resizable、
scrollbar、select、sheet、sidebar、skeleton、slider、switch、table、tabs、tag、
textarea、time_picker、toast、toggle、tooltip、tree、virtual_list…

**怎么用这个画廊学习**：跑 `story`，左侧选组件，右上角常有一个 Options 下拉，
可以切换 disabled/loading/size/selected 等状态；每个页面的 `.cpp` 就是该组件的
全部用法示例（比文档更准）。

### 6.3 综合示例怎么读

**system_monitor**（`examples/system_monitor.cpp`）——一个真实的仪表盘：

```
TitleBar（窗口标题栏）
  ├── 折线/面积图：CPU、内存、网络历史
  ├── Table：进程列表（虚拟化行）
  └── StatusBar
```

它同时用到了：主题取色、`AreaChart` 数据绑定、`Table` 的虚拟化、`TitleBar`/`StatusBar`
布局，是"kit 组件如何组合成一屏"的最好样本。

**editor**（`examples/editor.cpp`）——最大的一页：文本视图、语法高亮、diff、对话框、
菜单、快捷键、文件选择器。它展示了 kit 的"应用级组合"：多个实体（文档、diff、对话框）
通过 `Subscribe`/`Notify` 协作。

---

## 7. 建议的阅读顺序

1. `examples/hello_world.cpp` — 骨架与 Init
2. `src/ui/theme.h` 的 `Theme`/`ThemeTokens`，`ThemeNow` — 颜色从哪来
3. `src/ui/button.h` + `button.cpp` — builder 模式与主题取值
4. `src/ui/label.h`、`ui/badge.h` — 简单组件
5. `src/ui/input.h` — 受控组件与 `InputState`
6. `src/ui/dialog.h` + `Deferred` — 浮层
7. `src/ui/table.h`、`ui/list.h` — 虚拟化
8. `src/ui/chart.h` + `chart_paint.cpp` — 图表（配 `docs/design-gpui.md` 的 canvas 部分）
9. `examples/story/button.cpp`、`input.cpp`、`table.cpp` — 每页一个真实用法
10. `src/ui/lib.h` — 组件总索引（60 多个头文件）

---

## 8. 两层的分界（写代码时的判断标准）

| 想做的事 | 放哪一层 |
|---|---|
| 新控件、新配色、新交互外观 | `src/ui`（kit） |
| 新布局能力、新绘制原语、新窗口能力 | `src/gpui` |
| 与具体项目无关的通用算法（刻度、比例尺、文本排版） | `src/base` |
| 业务界面 | `examples/` 或你自己的项目 |

判断标准很简单：**gpui 不认识"按钮"和"主题"，kit 不认识"窗口句柄"和"绘制后端"**。
写的时候如果发现需要在 `src/gpui` 里写 `component::`，那说明设计错了——构建期检查会直接拦下。

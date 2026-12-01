# kit 控件参考手册

每个控件写五件事：**功能**（它解决什么问题、有哪些状态）、**构造**（真实签名）、**属性函数**（每个函数的参数和源码里的注释说明）、**枚举/外观**、**用法**（真实片段）。

属性函数的“说明”列取自 `src/ui/<name>.h` 里声明上方的注释，也就是作者自己的话；没有注释的留空。

共 **66** 个控件，前缀都是 `component::`。

## 目录

- **基础元素**：[`label`](#label)、[`button`](#button)、[`icon`](#icon)、[`kbd`](#kbd)、[`link`](#link)、[`tag`](#tag)、[`badge`](#badge)、[`avatar`](#avatar)、[`separator`](#separator)、[`skeleton`](#skeleton)、[`shimmer`](#shimmer)、[`spinner`](#spinner)、[`progress`](#progress)、[`empty`](#empty)
- **输入与选择**：[`input`](#input)、[`checkbox`](#checkbox)、[`radio`](#radio)、[`switch`](#switch)、[`slider`](#slider)、[`stepper`](#stepper)、[`rating`](#rating)、[`select`](#select)、[`combobox`](#combobox)、[`color_picker`](#color_picker)、[`form`](#form)
- **容器与布局**：[`group_box`](#group_box)、[`sidebar`](#sidebar)、[`sheet`](#sheet)、[`resizable`](#resizable)、[`scroll`](#scroll)、[`collapsible`](#collapsible)、[`accordion`](#accordion)、[`carousel`](#carousel)、[`dock`](#dock)、[`tab`](#tab)、[`toolbar`](#toolbar)、[`setting`](#setting)
- **浮层与菜单**：[`dialog`](#dialog)、[`alert`](#alert)、[`popover`](#popover)、[`hover_card`](#hover_card)、[`tooltip`](#tooltip)、[`menu`](#menu)、[`native_menu`](#native_menu)、[`pagination`](#pagination)、[`command`](#command)、[`notification`](#notification)、[`message_scroller`](#message_scroller)
- **数据展示**：[`table`](#table)、[`data_table`](#data_table)、[`list`](#list)、[`virtual_list`](#virtual_list)、[`searchable_list`](#searchable_list)、[`tree`](#tree)、[`description_list`](#description_list)、[`questionnaire`](#questionnaire)、[`chart`](#chart)、[`diff`](#diff)、[`attachment`](#attachment)、[`bubble`](#bubble)、[`message`](#message)
- **窗口与导航**：[`title_bar`](#title_bar)、[`status_bar`](#status_bar)、[`breadcrumb`](#breadcrumb)
- **其他**：[`speech`](#speech)、[`touch_selection`](#touch_selection)

## 基础元素

<a id="label"></a>

### `label`

文本标签：字号、字重、颜色、行高、对齐、下划线；`Secondary` 加一段次要说明，`Masked` 打码，`Highlights` 高亮匹配子串。

**构造**

```cpp
Label* Label::New(Ctx* cx, Str text, const char* file = __builtin_FILE(), int line = __builtin_LINE(), int column = GPUI_CALLER_COLUMN())
```

**属性函数（11 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `HighlightedLabel` | `Ctx* cx, Str text, Str query` | — |
| `Id` | `Str value` | Labels built at one call site need distinct ids when they are siblings. |
| `Secondary` | `Str s` | — |
| `Masked` | `bool v` | — |
| `Semibold` | `—` | — |
| `Font` | `float px` | — |
| `Highlights` | `HighlightsMatch matched` | — |
| `Highlights` | `Str matched, bool prefix = false` | Compatibility convenience over HighlightsMatch::Full/Prefix. |
| `TextCenter` | `—` | — |
| `TextRight` | `—` | — |
| `LineHeight` | `float mult` | — |

**枚举/外观**

- `HighlightsMatchKind`：Prefix / Full

**用法**（摘自 `examples/story/label.cpp`）

```cpp
    defCol->Child(component::Label::New(cx, StrL("Account details"))->IntoEl());
    defCol->Child(component::Label::New(cx, StrL("Company address"))
                      ->Secondary(StrL("Optional"))
                      ->IntoEl());
    defCol->Child(component::Label::New(cx, StrL("Workspace owner"))
                      ->Secondary(StrL("Administrator"))
                      ->Semibold()
                      ->IntoEl());
    StorySectionAdd(def, defCol);
    page->Child(def);

    El* hi = StorySection(cx, "Highlighting",
                          "Find matching text across Latin and CJK content.");
    StorySectionBody(hi)->W(560)->ItemsCenter();
    if (!self->seeded) {
        self->seeded = true;
        InputSetPlaceholder(&self->search, StrL("Search labels"));
    }
    if (self->search.focused) {
        cx->win->input = &self->search;
    }
    El* hiCol = Div(a)->FlexCol()->Gap(12)->W(320);
```

**源码**：`src/ui/label.h`

<a id="button"></a>

### `button`

按钮。`ButtonVariant` 决定外观（默认/主色/次色/危险/警告/成功/信息/幽灵/链接），`WithSize` 决定尺寸，可带左侧图标、加载中、选中态和禁用态。`ButtonIcon` 是只有图标的按钮。

**构造**

```cpp
Button* Button::New(Ctx* cx, Str id)
ButtonIcon* New(Ctx* cx, IconName icon)
ButtonIcon* New(Ctx* cx, component::Icon* icon)
```

**属性函数（98 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `LoadingIcon` | `IconName value` | — |
| `LoadingIcon` | `component::Icon* value` | — |
| `Loading` | `bool value` | — |
| `WithSize` | `UiSize value` | — |
| `Size` | `float value` | — |
| `WithVariant` | `Button* button, ButtonVariant variant` | — |
| `Primary` | `Button* button` | — |
| `Secondary` | `Button* button` | — |
| `Danger` | `Button* button` | — |
| `Warning` | `Button* button` | — |
| `Success` | `Button* button` | — |
| `Info` | `Button* button` | — |
| `Ghost` | `Button* button` | — |
| `Link` | `Button* button` | — |
| `Text` | `Button* button` | — |
| `Custom` | `Button* button, const ButtonCustomVariant& variant` | — |
| `Label` | `Str s` | — |
| `Icon` | `IconName n` | — |
| `Icon` | `ButtonIcon* value` | — |
| `WithVariant` | `ButtonVariant value` | — |
| `IconColor` | `Rgba c` | — |
| `IconRight` | `IconName n` | — |
| `Primary` | `—` | — |
| `Secondary` | `—` | — |
| `Danger` | `—` | — |
| `Warning` | `—` | — |
| `Success` | `—` | — |
| `Info` | `—` | — |
| `Ghost` | `—` | — |
| `Link` | `—` | — |
| `Text` | `—` | — |
| `Outline` | `—` | — |
| `Rounded` | `ButtonRounded value` | — |
| `Rounded` | `float px` | — |
| `Compact` | `—` | — |
| `JustifyStart` | `bool v = true` | `.justify_start()`: a full-width button whose content sits at its leading edge rather than in the middle. |
| `Selected` | `bool v` | — |
| `Open` | `bool v` | Selectable::open: the trigger's open state, stored apart from selected. |
| `SelectedStyle` | `const StateStyle& s` | — |
| `DisabledStyle` | `const StateStyle& s` | — |
| `DropdownCaret` | `bool v = true` | — |
| `HoverGroup` | `bool v = true` | Crate-private in Rust: only DropdownButton joins its halves this way. |
| `HoverGroupHeld` | `bool v` | — |
| `Custom` | `Rgba c` | — |
| `Custom` | `const ButtonCustomVariant& value` | — |
| `Extra` | `El* e` | — |
| `Child` | `El* e` | — |
| `Children` | `El** values, int count` | — |
| `Loading` | `bool v` | — |
| `Disabled` | `bool v` | — |
| `WithSize` | `UiSize s` | — |
| `Size` | `float px` | Sizable's Size::Size(px): a square button of exactly this many pixels, which is what the Custom size section asks for. |
| `LoadingIcon` | `IconName n` | ButtonIcon::loading_icon: what spins in place of `icon` while loading. |
| `TabIndex` | `int v` | FocusableExt::focus_ring: no focus appearance on this control. FocusHandle::tab_index / tab_stop: where this control sits in the Tab order, and whether Tab stop |
| `TabStop` | `bool v` | — |
| `FocusRing` | `bool v` | — |
| `TrackFocus` | `FocusHandle handle` | — |
| `Tooltip` | `Str s` | — |
| `TooltipPlacement` | `gpui::Placement placement` | tooltip_placement: prefer a side for the tooltip, falling back when it does not fit. Applies to `Tooltip`; omitting it keeps automatic positioning, and setting  |
| `TooltipShowDelay` | `int ms` | tooltip_show_delay: how long the pointer rests before the tooltip shows. Zero shows at once. Applies to `Tooltip`. |
| `AccessibilityLabel` | `Str s` | — |
| `AccessibilityId` | `Str s` | — |
| `Role` | `AccessibilityRole role` | — |
| `Toggled` | `bool v = true` | Accessibility state only; Selected controls the visual state. |
| `AriaExpanded` | `bool expanded` | Optional expanded state for the disclosure this button controls. |
| `OnClick` | `Listener l` | — |
| `OnHover` | `Listener l` | — |
| `OnClickAction` | `uint32_t action, int64_t arg = 0` | — |
| `ClearButton` | `Ctx* cx` | input/clear_button.rs: the "clean" X button a cleanable input, a select and a date picker show — xsmall, text style, out of the Tab order. The caller adds OnCli |
| `WithVariant` | `Toggle* toggle, ToggleVariant variant` | — |
| `Ghost` | `Toggle* toggle` | — |
| `Outline` | `Toggle* toggle` | — |
| `WithVariant` | `ToggleGroup* group, ToggleVariant variant` | — |
| `Ghost` | `ToggleGroup* group` | — |
| `Outline` | `ToggleGroup* group` | — |
| `Tooltip` | `Str value` | — |
| `Label` | `Str value` | — |
| `Icon` | `IconName value` | — |
| `Child` | `El* value` | — |
| `Checked` | `bool value` | — |
| `W` | `float value` | — |
| `OnClick` | `Listener value` | — |
| `BorderCorners` | `bool tl, bool tr, bool br, bool bl` | — |
| `BorderEdges` | `bool top, bool right, bool bottom, bool left` | — |
| `WithVariant` | `ToggleVariant value` | — |
| `Disabled` | `bool value` | — |
| `Child` | `Toggle* value` | — |
| `Children` | `Toggle** values, int count` | — |
| `Segmented` | `bool value = true` | — |
| `Single` | `bool value = true` | — |
| `Button_` | `component::Button* b` | — |
| `Menu` | `PopupMenu* m` | — |
| `MenuAccessibilityLabel` | `Str label` | The screen-reader name of the caret trigger. Empty keeps the localized "More options". |
| `Child` | `Button* b` | — |
| `Children` | `Button** values, int count` | — |
| `Multiple` | `bool v` | — |
| `Vertical` | `bool v = true` | — |
| `Layout` | `Axis value` | — |

**枚举/外观**

- `ButtonRounded`：None / Small / Medium / Large / Size
- `ButtonVariant`：Default / Primary / Secondary / Danger / Info / Success / Warning / Ghost / Link / Text
- `ButtonIconVariant`：Icon / Spinner / Progress
- `ToggleVariant`：Ghost / Outline

**用法**（摘自 `examples/story/button.cpp`）

```cpp
    component::Button* b = component::Button::New(cx, Str(id))
                               ->WithSize(self->toolbar.size)
                               ->Disabled(self->disabled)
                               ->Selected(self->selected)
                               ->Loading(self->loading);
    if (self->compact) {
        b->Compact();
    }
    return b;
}

static component::ButtonIcon* ProgressIcon(Ctx* cx, float value, Rgba color,
                                           bool hasColor) {
    component::ProgressCircle* p =
        component::ProgressCircle::New(cx)->Value(value)->Label(false);
    if (hasColor) {
        p->Color(color);
    }
    return component::ButtonIcon::New(cx, p);
}

struct BtnVarSpec {
```

**源码**：`src/ui/button.h`

<a id="icon"></a>

### `icon`

图标。`IconName` 是内置图标集（字节码编进运行时，不需要资源目录），可设尺寸、颜色、旋转与变换。

**构造**

```cpp
Icon* Icon::New(Ctx* cx, IconName name)
Icon* Icon::New(Ctx* cx, IconNamed named)
```

**属性函数（9 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `View` | `Ctx* cx, IconName name` | — |
| `Empty` | `Ctx* cx` | — |
| `Path` | `Str assetPath` | Replaces any previously set path or SVG data. |
| `Data` | `Str svg` | Set raw SVG bytes without registering an asset path. Replaces any previously set path or data. Parsing and rendering follow the SVG reader every asset goes thro |
| `Size` | `float v` | — |
| `Size` | `UiSize v` | — |
| `Color` | `Rgba c` | — |
| `Transform` | `float turns` | GPUI rotations are turns: 0.25 is ninety degrees clockwise. |
| `Rotate` | `float turns` | — |

**枚举/外观**

- `IconSource`：Path / Data

**用法**（摘自 `examples/markdown.cpp`）

```cpp
                    ->Child(component::Icon::New(cx, IconName::Info)->IntoEl())
                    ->Child(TextEl(a, StrL("Note")));
    return Div(a)
        ->FlexCol()
        ->Pad(12)
        ->Radius(th.radiusLg)
        ->Border(1, RgbaOpacity(th.info, 0.3f))
        ->Bg(RgbaOpacity(th.info, 0.08f))
        ->Child(title);
}

static El* RenderCardSurface(Ctx* cx, void*) {
    const Theme& th = ThemeNow(cx->app);
    return Div(cx->a)
        ->FlexCol()
        ->Pad(16)
        ->Radius(th.radiusLg)
        ->Border(1, th.border)
        ->Bg(th.secondary);
}

static void OnReveal(MarkdownApp* self, Ctx* cx,
```

**源码**：`src/ui/icon.h`

<a id="kbd"></a>

### `kbd`

键盘按键样式（`⌘K` 这类），可以按字符串（`Cmd-K`）或按已绑定的 action 自动取快捷键。

**构造**

```cpp
Kbd* Kbd::New(Ctx* cx, Str stroke)
Kbd* Kbd::New(Ctx* cx, Keystroke stroke)
```

**属性函数（4 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Label` | `Ctx* cx, Str label` | A literal key hint, such as a range or a choice of keys. |
| `ForActionAtFocus` | `Ctx* cx, uint32_t action, FocusHandle focus` | — |
| `Appearance` | `bool v` | — |
| `Outline` | `—` | — |

**用法**（摘自 `examples/story/kbd.cpp`）

```cpp
        row->Child(component::Kbd::New(cx, kStrokes[i])->IntoEl());
    }
    StorySectionAdd(def, row);
    page->Child(def);

    El* out =
        StorySection(cx, "Outlined",
                     "An outlined treatment adds emphasis on dense surfaces.");
    StorySectionBody(out)->W(560);
    El* row2 = Div(a)->FlexRow()->W(kFill)->JustifyCenter()->Gap(8)->FlexWrap();
    for (int i = 0; i < 3; i++) {
        row2->Child(component::Kbd::New(cx, kStrokes[i == 2 ? 7 : i])
                        ->Outline()
                        ->IntoEl());
    }
    StorySectionAdd(out, row2);
    page->Child(out);

    El* labels = StorySection(cx, "Label",
                              "Shows text that is not a single keystroke, such "
                              "as a range or a choice of keys.");
    StorySectionBody(labels)->W(560);
```

**源码**：`src/ui/kbd.h`

<a id="link"></a>

### `link`

超链接文本：可带下划线、外部链接图标、点击回调；`Href` 是目标地址。

**构造**

```cpp
Link* Link::New(Ctx* cx, Str id)
```

**属性函数（5 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Href` | `Str s` | — |
| `Text` | `Str s` | — |
| `Disabled` | `bool v` | — |
| `OnOpen` | `Listener fn` | — |
| `Child` | `El* e` | — |

**源码**：`src/ui/link.h`

<a id="tag"></a>

### `tag`

标签：可关闭、可选中的小标签，六种颜色语义（primary/secondary/danger/…）与描边样式，尺寸可变。

**构造**

```cpp
Tag* Tag::New(Ctx* cx, Str text)
```

**属性函数（10 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Primary` | `—` | — |
| `Secondary` | `—` | — |
| `Danger` | `—` | — |
| `Success` | `—` | — |
| `Warning` | `—` | — |
| `Info` | `—` | — |
| `Outline` | `—` | — |
| `WithSize` | `UiSize s` | — |
| `Radius` | `float v` | — |
| `Child` | `El* e` | — |

**枚举/外观**

- `TagVariant`：Primary / Secondary / Danger / Success / Warning / Info

**用法**（摘自 `examples/story/tag.cpp`）

```cpp
        component::Tag* t = component::Tag::New(cx, Str(labels[i]))
                                ->WithSize(self->toolbar.size);
        fns[i](t);
        if (outline) {
            t->Outline();
        }
        if (radius >= 0) {
            t->Radius(radius);
        }
        row->Child(t->IntoEl());
    }
    if (radius < 0) {
        component::Tag* c =
            component::Tag::New(cx, StrL("Custom"))
                ->Custom(indigo, outline ? indigo : indigo50, indigo)
                ->WithSize(self->toolbar.size);
        if (outline) {
            c->Outline();
        }
        row->Child(c->IntoEl());
    }
    return row;
```

**源码**：`src/ui/tag.h`

<a id="badge"></a>

### `badge`

徽标：数字（超过上限显示 `99+`）、纯文本或一个状态点，常挂在列表项、按钮或标签右侧。

**构造**

```cpp
Badge* Badge::New(Ctx* cx)
```

**属性函数（7 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Count` | `uint64_t n` | — |
| `Max` | `uint64_t n` | — |
| `Dot` | `—` | — |
| `Icon` | `IconName n` | — |
| `Color` | `Rgba c` | — |
| `WithSize` | `UiSize s` | — |
| `Child` | `El* c` | — |

**枚举/外观**

- `BadgeKind`：Number / Dot / Icon

**用法**（摘自 `examples/story/badge.cpp`）

```cpp
                    component::Badge::New(cx)
                        ->WithSize(size)
                        ->Count(3)
                        ->Child(IconEl(a, IconName::Bell, UiIconPx(cx, size)))
                        ->IntoEl());
    StorySectionAdd(icons,
                    component::Badge::New(cx)
                        ->WithSize(size)
                        ->Count(103)
                        ->Child(IconEl(a, IconName::Inbox, UiIconPx(cx, size)))
                        ->IntoEl());
    page->Child(icons);

    El* counts = BadgeSection(cx, "Count", 512);
    StorySectionAdd(counts, component::Badge::New(cx)
                                ->WithSize(size)
                                ->Count(3)
                                ->Child(Face(cx, size, "5518"))
                                ->IntoEl());
    StorySectionAdd(counts, component::Badge::New(cx)
                                ->WithSize(size)
                                ->Count(103)
```

**源码**：`src/ui/badge.h`

<a id="avatar"></a>

### `avatar`

头像。`Avatar` 显示图片或姓名首字，`AvatarGroup` 把多个头像叠成一排并显示“+N”，底部小圆点表示在线状态。

**构造**

```cpp
Avatar* Avatar::New(Ctx* cx)
AvatarGroup* New(Ctx* cx)
```

**属性函数（12 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Name` | `Str s` | Avatar::name: the whole name, of which the fallback shows the initials and off which its color is picked. |
| `Src` | `Str url` | — |
| `Initials` | `Str s` | — |
| `Bg` | `Background c` | — |
| `Size` | `float v` | — |
| `WithSize` | `UiSize s` | — |
| `Radius` | `float v` | — |
| `Border` | `float w, Rgba c` | — |
| `Placeholder` | `IconName n` | — |
| `Child` | `Avatar* av` | — |
| `Limit` | `int v` | — |
| `Ellipsis` | `—` | — |

**用法**（摘自 `examples/story/avatar.cpp`）

```cpp
    return component::Avatar::New(cx)->Src(Str(kAvatars[ix]));
}

El* AvatarStory::Render(AvatarStory* self, Ctx* cx) {
    Arena* a = cx->a;
    const Theme& th = ThemeNow(cx->app);
    UiSize size = self->toolbar.size;
    El* page = Div(a)->FlexCol()->Gap(12)->W(kFill);
    page->Child(StoryToolbar(cx, self));

    // Image and Fallback are both .w_128().
    El* img = StorySection(cx, "Image", "Use an image when one is available.");
    StorySectionBody(img)->W(512);
    StorySectionAdd(
        img, Face(cx, 0)->Name(StrL("Jason Lee"))->WithSize(size)->IntoEl());
    StorySectionAdd(img, Face(cx, 1)->WithSize(size)->IntoEl());
    page->Child(img);

    El* fb = StorySection(
        cx, "Fallback", "Show initials or an icon when no image is available.");
    StorySectionBody(fb)->W(512);
    StorySectionAdd(fb, component::Avatar::New(cx)
```

**源码**：`src/ui/avatar.h`

<a id="separator"></a>

### `separator`

（暂无摘要）

**构造**

```cpp
（本组件没有自己的 New，通过子类型或静态函数构造，见属性表）
```

**属性函数（5 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Vertical` | `Ctx* cx` | — |
| `Horizontal` | `Ctx* cx` | — |
| `Dashed` | `—` | — |
| `Label` | `Str s` | — |
| `Color` | `Rgba c` | — |

**枚举/外观**

- `SeparatorStyle`：Solid / Dashed

**源码**：`src/ui/separator.h`

<a id="skeleton"></a>

### `skeleton`

骨架占位块：用几块灰条模拟内容形状，加载完成前占位。

**构造**

```cpp
Skeleton* Skeleton::New(Ctx* cx)
```

**属性函数（3 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Secondary` | `—` | — |
| `W` | `float v` | — |
| `H` | `float v` | — |

**用法**（摘自 `examples/story/skeleton.cpp`）

```cpp
        component::Skeleton::New(cx)->W(48)->H(48)->IntoEl()->Radius(24));
    El* lines = Div(a)->FlexCol()->Gap(8)->Flex1();
    lines->Child(component::Skeleton::New(cx)->W(kFill)->H(16)->IntoEl());
    lines->Child(component::Skeleton::New(cx)->W(kFill)->H(16)->IntoEl()->WFrac(
        2.f / 3.f));
    textRow->Child(lines);
    StorySectionAdd(text, textRow);
    page->Child(text);

    El* card = StorySection(
        cx, "Card", "Combines media and text placeholders in a content card.");
    StorySectionBody(card)->W(360);
    // The column has no width of its own in Rust, so it shrink-wraps to its
    // widest child — the 200px line at the bottom — and the two w_full
    // skeletons above follow it.
    El* cardCol = Div(a)->FlexCol()->Gap(8)->W(200);
    cardCol->Child(component::Skeleton::New(cx)->W(kFill)->H(180)->IntoEl());
    cardCol->Child(component::Skeleton::New(cx)->W(kFill)->H(16)->IntoEl());
    cardCol->Child(component::Skeleton::New(cx)->W(200)->H(16)->IntoEl());
    StorySectionAdd(card, cardCol);
    page->Child(card);
    return page;
```

**源码**：`src/ui/skeleton.h`

<a id="shimmer"></a>

### `shimmer`

骨架屏流光：文字或块上扫过一条高光，可配时长、高光色、扩散与方向。

**构造**

```cpp
ShimmerText* New(Ctx* cx, Str text)
```

**属性函数（9 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Id` | `Str value` | An explicit animation identity, for sibling labels that read alike. |
| `WithShimmerStyle` | `const ShimmerStyle& style` | — |
| `Duration` | `float ms` | — |
| `HighlightColor` | `Rgba color` | — |
| `Spread` | `ShimmerSpread value` | — |
| `Spread` | `float fraction` | — |
| `Reverse` | `bool value = true` | — |
| `Once` | `bool value = true` | — |
| `Fg` | `Rgba color` | Styled::text_color, and the colour the highlight is mixed into. |

**枚举/外观**

- `Kind`：Relative / Absolute

**源码**：`src/ui/shimmer.h`

<a id="spinner"></a>

### `spinner`

加载指示器：旋转动画，可配速度、缓动、图标、颜色与尺寸。

**构造**

```cpp
Spinner* Spinner::New(Ctx* cx)
```

**属性函数（8 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Speed` | `float ms` | — |
| `Ease` | `EaseFn fn` | — |
| `Id` | `Str v` | — |
| `WithSize` | `UiSize s` | — |
| `Size` | `float v` | — |
| `Icon` | `IconName n` | — |
| `IconData` | `Str svg` | — |
| `Color` | `Rgba c` | — |

**用法**（摘自 `examples/story/spinner.cpp`）

```cpp
    StorySectionAdd(def, component::Spinner::New(cx)->WithSize(size)->IntoEl());
    page->Child(def);

    El* color = SpinnerSection(
        cx, "Color", "Use a color that suits the surrounding status.");
    StorySectionAdd(
        color,
        component::Spinner::New(cx)->WithSize(size)->Color(th.blue)->IntoEl());
    StorySectionAdd(
        color,
        component::Spinner::New(cx)->WithSize(size)->Color(th.green)->IntoEl());
    page->Child(color);

    El* csz = SpinnerSection(cx, "Custom size",
                             "A fixed pixel size is also supported.");
    StorySectionAdd(csz, component::Spinner::New(cx)->Size(64)->IntoEl());
    page->Child(csz);

    El* ic = SpinnerSection(cx, "Icon", "Replace the default spinner glyph.");
    StorySectionAdd(ic, component::Spinner::New(cx)
                            ->WithSize(size)
                            ->Icon(IconName::LoaderCircle)
```

**源码**：`src/ui/spinner.h`

<a id="progress"></a>

### `progress`

进度条：确定态（0..1 或 0..100）与不确定态（`Loading`），可带标签与自定义颜色。

**构造**

```cpp
Progress* Progress::New(Ctx* cx)
ProgressCircle* New(Ctx* cx)
```

**属性函数（10 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Value` | `float v` | — |
| `W` | `float v` | — |
| `H` | `float v` | — |
| `Loading` | `bool v` | — |
| `Id` | `Str v` | — |
| `AccessibilityLabel` | `Str s` | Set the accessible name exposed by the progress indicator. |
| `WithSize` | `UiSize s` | Sizable: the bar's height, 4 / 6 / 8 / 10 px or a custom one. |
| `Size` | `float v` | — |
| `Color` | `Rgba c` | — |
| `Label` | `bool v` | — |

**用法**（摘自 `examples/story/progress.cpp`）

```cpp
    card->Child(component::Progress::New(cx)
                    ->Id(StrL("upload"))
                    ->Value(self->value)
                    ->Loading(self->loading)
                    ->W(kFill)
                    ->IntoEl());
    El* foot = Div(a)->FlexRow()->W(kFill)->JustifyBetween()->ItemsCenter();
    foot->Child(StoryTxt(cx, StrL("24.8 MB of 96 MB"), 12, th.mutedFg));
    foot->Child(StoryTxt(cx, StrL("About 1 min left"), 12, th.mutedFg));
    card->Child(foot);
    StorySectionAdd(upload, card);
    page->Child(upload);

    El* circ = StorySection(
        cx, "Circular", "Use a compact radial indicator for focused tasks.");
    StorySectionBody(circ)->W(560)->ItemsCenter();
    El* circBox = Div(a)
                      ->FlexRow()
                      ->W(400)
                      ->ItemsCenter()
                      ->Gap(20)
                      ->Pad(16)
```

**源码**：`src/ui/progress.h`

<a id="empty"></a>

### `empty`

空状态：图标/插图 + 标题 + 描述 + 操作按钮，列表与搜索无结果时用。

**构造**

```cpp
EmptyHeader* New(Ctx* cx)
```

**属性函数（7 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `WithVariant` | `EmptyMediaVariant value` | — |
| `Media` | `EmptyMedia* value` | — |
| `Title` | `EmptyTitle* value` | — |
| `Description` | `EmptyDescription* value` | — |
| `Refine` | `const Style& value, uint32_t fields` | — |
| `Header` | `EmptyHeader* value` | — |
| `Content` | `EmptyContent* value` | — |

**枚举/外观**

- `EmptyMediaVariant`：Default / Icon

**源码**：`src/ui/empty.h`

## 输入与选择

<a id="input"></a>

### `input`

单行输入框。`InputState` 保存文本、选区、光标与撤销历史；组件支持前后缀图标、清空按钮、遮罩（密码）、对齐、只读/禁用、内容类型（文本/数字/密码）与校验状态，IME 由平台层处理。

Rust 原版说明：A shared frame around one text control and its addons.  The parts follow shadcn's input group: [`InputGroup`] is the frame, [`InputGroupInput`] and [`InputGroupTextarea`] are the ordinary [`Input`] and [`Textarea`] placed in it, [`InputGroupAddon`] holds text, icons and buttons on one of its four sides, [`InputGroupButton`] is a [`Button`] with compact input-group presentation and [`InputGroupText

**构造**

```cpp
Input* Input::New(Ctx* cx, Str id, InputState* state)
InputToken* New(Ctx* cx, const InlineTokenContext& context)
SearchPanel* New(Ctx* cx, Str id, InputState* target)
```

**属性函数（84 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Label` | `Str s` | — |
| `List` | `component::List* suggestions` | Offer a normal List without taking focus or restricting the input value. |
| `List` | `Entity<ListState> list, const ListDelegate& delegate` | — |
| `WithSize` | `UiSize s` | — |
| `Align` | `InputAlign v` | — |
| `Disabled` | `bool v` | — |
| `Readonly` | `bool v = true` | — |
| `ContentType` | `InputContentType value` | — |
| `Role` | `AccessibilityRole role` | AccessibilityRole::None is the presentational override. |
| `AccessibilityId` | `Str id` | — |
| `AriaLabel` | `Str label` | — |
| `Cleanable` | `bool v = true` | — |
| `Masked` | `bool v` | — |
| `MaskToggle` | `bool v = true` | — |
| `Appearance` | `bool v` | — |
| `FocusRing` | `bool v` | FocusableExt::focus_ring: no focus appearance on this control. |
| `TextColor` | `Rgba c` | — |
| `OnClear` | `Listener fn` | — |
| `OnToggleMask` | `Listener fn` | — |
| `Prefix` | `El* el` | Rust's Input::prefix / Input::suffix: content inside the border box, on either side of the editor, inside the field's own padding. |
| `Suffix` | `El* el` | — |
| `W` | `float v` | Rust's Input fills its parent (`size_full`); a caller that puts one in a row next to other content sizes it with `.w(px(..))` instead. |
| `OnChange` | `Listener fn` | — |
| `OnFocus` | `Listener fn` | — |
| `Icon` | `IconName name` | — |
| `H` | `float value` | — |
| `WithSize` | `UiSize value` | — |
| `Font` | `float value` | — |
| `FontFamily` | `Str family` | Styled::font_family. Empty keeps theme.mono_font_family. |
| `GutterStyle` | `const component::GutterStyle& value` | — |
| `Appearance` | `bool value` | — |
| `Bordered` | `bool value` | — |
| `Disabled` | `bool value` | — |
| `Readonly` | `bool value = true` | — |
| `TabIndex` | `int value` | — |
| `Role` | `AccessibilityRole value` | — |
| `AriaLabel` | `Str value` | — |
| `Language` | `Str value` | — |
| `Decorations` | `const TextSpan* runs, int n` | — |
| `ActiveLine` | `bool value = true` | — |
| `IndentGuides` | `bool value = true` | — |
| `Searchable` | `bool value` | — |
| `Diagnostics` | `const Diagnostic* items, int n` | — |
| `Folding` | `bool value = true` | — |
| `Refine` | `const gpui::Style& value, uint32_t fields` | — |
| `UpdateQuery` | `int startOffset, Str query` | — |
| `Show` | `int offset, const CompletionItem* items, int n` | — |
| `Show` | `int offset, const CodeActionItem* items, int n` | — |
| `Rows` | `int n` | Rust sizes a textarea by rows (`auto_grow(min, max)`); without one it keeps the two-row default. An explicit height wins, as `.h(px(..))` does there. |
| `H` | `float px` | — |
| `SoftWrap` | `bool v` | — |
| `Bordered` | `bool v` | — |
| `Icon` | `IconName n` | — |
| `Icon` | `Str path` | — |
| `Tooltip` | `Str s` | — |
| `TooltipShowDelay` | `int ms` | — |
| `AriaLabel` | `Str s` | — |
| `WithVariant` | `ButtonVariant v` | — |
| `Loading` | `bool v` | — |
| `Outline` | `—` | — |
| `OnClick` | `Listener fn` | — |
| `Child` | `El* el` | — |
| `RenderInGroup` | `bool disabled` | render_in_group: a group that is disabled disables its buttons too. |
| `Align` | `InputGroupAddonAlignment v` | — |
| `Child` | `InputGroupButton* button` | — |
| `Input` | `::gpui::component::Input* control` | — |
| `Input` | `Textarea* control` | — |
| `Addon` | `InputGroupAddon* addon` | — |
| `Invalid` | `bool v` | — |
| `AccessibilityLabel` | `Str label` | The name a screen reader announces. It does not change what is shown. |
| `Stepper` | `bool v` | Show the step buttons. Up and Down keep stepping when they are hidden. |
| `Bg` | `Background c` | — |
| `Step` | `double value` | InputState::step / step_by / set_step and its directional bounds. |
| `StepBy` | `NumberStepByValueFn fn, int64_t arg = 0` | — |
| `NoStep` | `—` | — |
| `Min` | `double value` | — |
| `Max` | `double value` | — |
| `OnStep` | `Listener fn` | NumberInput::on_step, receiving NumberInputEvent. |
| `OnInc` | `Listener fn` | — |
| `OnDec` | `Listener fn` | — |
| `Id` | `Str s` | — |
| `Slots` | `int n` | — |
| `Groups` | `int n` | — |
| `CellSize` | `float px` | — |

**枚举/外观**

- `AnyInputKind`：None / Input / Textarea / Editor / Otp
- `InputAlign`：Left / Center / Right / Start
- `InputContentType`：Name / NamePrefix / GivenName / MiddleName / FamilyName / NameSuffix / Nickname / JobTitle / OrganizationName / Location
- `InputGroupAddonAlignment`：InlineStart / InlineEnd / BlockStart / BlockEnd

**用法**（摘自 `examples/story/input.cpp`）

```cpp
    return component::Input::New(cx, StoryFmt(cx, "input-%d", slot),
                                 &self->fields[slot])
        ->WithSize(self->toolbar.size)
        ->OnFocus(ListenerArg(focus, slot))
        ->OnClear(ListenerArg(clear, slot));
}

// context_menu(..) on the "Context menu" field: Custom Action (which is
// SelectAll), a separator, then Copy and Paste. A row's id is its action.
static void OnCustomMenuSelect(InputStory* self, Ctx* cx, const ClickEvent*,
                               int64_t action) {
    InputPerform(&self->fields[InCustomMenu], cx, (InputAction)action, false);
    Notify(cx);
}

static component::NativeMenu* CustomInputMenu(Ctx*, component::NativeMenu* menu,
                                              void* data) {
    InputStory* self = (InputStory*)data;
    return menu->Menu(StrL("Custom Action"), (int64_t)InputAction::SelectAll)
        ->Separator()
        ->Menu(StrL("Copy"), (int64_t)InputAction::Copy)
        ->Menu(StrL("Paste"), (int64_t)InputAction::Paste)
```

**源码**：`src/ui/input.h`

<a id="checkbox"></a>

### `checkbox`

复选框。支持三态：选中 / 未选中 / 部分选中（`Indeterminate`），可带标签、说明与禁用态。

**构造**

```cpp
Self* New(Ctx* cx, Str id) { Self* self = ArenaNew<Self>(cx->a)
```

**属性函数（6 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `ChoiceRow` | `Ctx* cx, El* row, const ChoiceFields& f` | The row around the indicator, built from what gpui_base's Checkbox or Radio returned: Tab and focus settings, h_flex().gap_2().items_start(), and the announced  |
| `Indeterminate` | `bool value = true` | — |
| `Child` | `El* e` | — |
| `W` | `float v` | — |
| `Role` | `AccessibilityRole role` | — |
| `ChoiceMark` | `Ctx* cx, Str id, IconName mark, bool disabled, float size` | — |

**用法**（摘自 `examples/story/checkbox.cpp`）

```cpp
    StorySectionAdd(def, component::Checkbox::New(cx, StrL("updates"))
                             ->WithSize(size)
                             ->Checked(self->checks[0])
                             ->Label(StrL("Product updates"))
                             ->OnClick(Listen(cx, &SetCheck0))
                             ->IntoEl());
    StorySectionAdd(def, component::Checkbox::New(cx, StrL("remember"))
                             ->WithSize(size)
                             ->Checked(self->checks[1])
                             ->Label(StrL("Remember this device"))
                             ->OnClick(Listen(cx, &SetCheck1))
                             ->IntoEl());
    page->Child(def);

    El* bare =
        StorySection(cx, "Without label",
                     "The label can be supplied by surrounding content.");
    StorySectionAdd(bare, component::Checkbox::New(cx, StrL("unlabelled"))
                              ->WithSize(size)
                              ->Checked(self->checks[2])
                              ->OnClick(Listen(cx, &SetCheck2))
                              ->IntoEl());
```

**源码**：`src/ui/checkbox.h`

<a id="radio"></a>

### `radio`

单选组：组内互斥，支持横向/纵向、禁用项与 `OnChange` 回调。

**构造**

```cpp
RadioGroup* New(Ctx* cx, Str id)
```

**属性函数（10 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Child` | `El* child` | — |
| `Vertical` | `Ctx* cx, Str id` | — |
| `Horizontal` | `Ctx* cx, Str id` | — |
| `Child` | `Radio* r` | — |
| `Child` | `Str label` | `impl From<&str> for Radio`: a bare label is a radio of its own. |
| `Selected` | `int ix` | — |
| `Disabled` | `bool v` | — |
| `WithSize` | `UiSize s` | — |
| `OnClick` | `Listener fn` | — |
| `OnChange` | `Listener fn` | — |

**用法**（摘自 `examples/story/radio.cpp`）

```cpp
        component::Radio* r = component::Radio::New(cx, Str(kDeliveryIds[i]))
                                  ->Label(Str(kDeliveryLabels[i]))
                                  ->Hint(Str(kDeliveryHints[i]));
        if (i == 2) {
            r->Disabled(true);
        }
        delivery->Child(r);
    }
    StorySectionAdd(del, delivery->IntoEl()->W(320));
    page->Child(del);

    El* bill =
        StorySection(cx, "Billing cycle",
                     "Horizontal groups work for short, related choices.");
    StorySectionBody(bill)->W(320)->ItemsCenter();
    StorySectionAdd(bill,
                    component::RadioGroup::Horizontal(cx, StrL("billing"))
                        ->WithSize(size)
                        ->Child(component::Radio::New(cx, StrL("monthly"))
                                    ->Label(StrL("Monthly")))
                        ->Child(component::Radio::New(cx, StrL("yearly"))
                                    ->Label(StrL("Yearly")))
```

**源码**：`src/ui/radio.h`

<a id="switch"></a>

### `switch`

开关：布尔值 + 标签，可禁用、带 tooltip、尺寸可变，支持键盘与焦点环。

**构造**

```cpp
Switch* Switch::New(Ctx* cx, Str id)
```

**属性函数（13 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Label` | `Str s` | — |
| `AccessibilityLabel` | `Str s` | Set the name a screen reader announces, when the visible label is not it. A switch's name comes from its Label by default; setting this replaces the announced n |
| `Checked` | `bool v` | — |
| `Disabled` | `bool v` | — |
| `WithSize` | `UiSize s` | — |
| `Color` | `Rgba c` | — |
| `Tooltip` | `Str s` | — |
| `TooltipShowDelay` | `int ms` | — |
| `FocusRing` | `bool v` | FocusableExt::focus_ring: no focus appearance on this control. |
| `TabIndex` | `int v` | — |
| `TabStop` | `bool v` | — |
| `OnClick` | `Listener fn` | — |
| `OnChange` | `Listener fn` | Semantic controlled-value spelling. OnClick is the compatibility alias; both replace the same callback. |

**用法**（摘自 `examples/story/switch.cpp`）

```cpp
        ->Child(component::Switch::New(cx, Str(id))
                    ->Checked(self->switches[slot])
                    ->WithSize(self->toolbar.size)
                    ->OnClick(on)
                    ->IntoEl());
}

El* SwitchStory::Render(SwitchStory* self, Ctx* cx) {
    Arena* a = cx->a;
    const Theme& th = ThemeNow(cx->app);
    El* page = Div(a)->FlexCol()->Gap(12)->W(kFill);
    page->Child(StoryToolbar(cx, self));

    // section(..).w_128().items_stretch(), holding one v_flex().w_full()
    // bordered list.
    El* def = StorySection(cx, "Default",
                           "Switches work well in a compact settings list.");
    StorySectionBody(def)->W(512)->ItemsStretch();
    El* list =
        Div(a)->FlexCol()->W(kFill)->Border(1, th.border)->Radius(th.radiusLg);
    list->Child(SwitchRow(cx, self, "Product updates",
                          "New features and release notes.", "switch1", 0,
```

**源码**：`src/ui/switch.h`

<a id="slider"></a>

### `slider`

滑块：`SliderState` 保存值，支持单值/区间、水平/垂直、刻度与数值提示、键盘方向键与 Tab 焦点。

**构造**

```cpp
Slider* Slider::New(Ctx* cx, Str id, SliderState* state)
```

**属性函数（11 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Reverse` | `bool v = true` | — |
| `Vertical` | `bool v = true` | — |
| `WithAxis` | `Axis v` | — |
| `Disabled` | `bool v = true` | — |
| `TabStop` | `bool v = true` | — |
| `TabIndex` | `int v` | — |
| `W` | `float px` | — |
| `WFill` | `—` | w_full(): the track fills the box it is given. |
| `Bg` | `Rgba c` | — |
| `AccessibilityLabel` | `Str s` | Sets the label exposed to accessibility clients. Forwarded to the base slider's existing Role::Slider node. |
| `OnChange` | `Listener fn` | cx.subscribe(&state, ..): the view hears SliderEvent::Change while the slider moves and Release when a pointer or keyboard gesture ends. |

**用法**（摘自 `examples/story/slider.cpp`）

```cpp
                   component::Slider::New(cx, StrL("volume"), &self->volume)
                       ->W(328)
                       ->OnChange(Listen(cx, &OnSliderChange))
                       ->IntoEl(),
                   false));
    page->Child(def);

    El* range = StorySection(cx, "Range",
                             "Choose minimum and maximum values together.");
    StorySectionBody(range)->W(512)->ItemsCenter();
    StorySectionAdd(
        range,
        SliderCard(cx, "Price range",
                   StoryFmt(cx, "$%.0f..%.0f", self->price.value.Start(),
                            self->price.value.End())
                       .s,
                   component::Slider::New(cx, StrL("price"), &self->price)
                       ->W(328)
                       ->OnChange(Listen(cx, &OnSliderChange))
                       ->IntoEl(),
                   true));
    page->Child(range);
```

**源码**：`src/ui/slider.h`

<a id="stepper"></a>

### `stepper`

步骤条：`Item` 定义每一步（图标/标签），`SelectedIndex` 当前步，可点击跳转、横向/纵向。

**构造**

```cpp
Stepper* Stepper::New(Ctx* cx, Str id)
StepperItem* New(Ctx* cx)
```

**属性函数（12 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Icon` | `IconName v` | — |
| `Child` | `El* e` | — |
| `Disabled` | `bool v` | — |
| `Item` | `StepperItem* item` | — |
| `SelectedIndex` | `int i` | — |
| `Layout` | `Axis v` | — |
| `Vertical` | `—` | — |
| `TextCenter` | `bool v` | — |
| `ItemsCenter` | `bool v = true` | `.items_center()` on the stepper itself: each step's row is centred on the cross axis rather than pinned to its start. |
| `WithSize` | `UiSize s` | — |
| `W` | `float px` | — |
| `OnClick` | `Listener fn` | — |

**用法**（摘自 `examples/story/stepper.cpp`）

```cpp
        h, component::Stepper::New(cx, StrL("stepper0"))
               ->WithSize(self->toolbar.size)
               ->Disabled(self->disabled)
               ->SelectedIndex(self->step[0])
               ->Item(component::StepperItem::New(cx)
                          ->Child(StepText(cx, StrL("Step 1"), nullptr, false)))
               ->Item(component::StepperItem::New(cx)
                          ->Child(StepText(cx, StrL("Step 2"), nullptr, false)))
               ->Item(component::StepperItem::New(cx)
                          ->Child(StepText(cx, StrL("Step 3"), nullptr, false)))
               ->OnClick(Listen(cx, &SetStep0))
               ->IntoEl());
    page->Child(h);

    El* ic = StorySection(cx, "Icon Stepper", nullptr);
    StorySectionBody(ic)->FlexCol()->W(480);
    static const IconName kIcons[4] = {IconName::Calendar, IconName::Inbox,
                                       IconName::Frame, IconName::Info};
    static const char* kIconLabels[4] = {"Order Details", "Shipping", "Preview",
                                         "Finish"};
    component::Stepper* icons = component::Stepper::New(cx, StrL("stepper1"))
                                    ->WithSize(self->toolbar.size)
```

**源码**：`src/ui/stepper.h`

<a id="rating"></a>

### `rating`

星级评分：`Value` 当前分、`Max` 总星数，可只读、自定义颜色与点击回调。

**构造**

```cpp
Rating* Rating::New(Ctx* cx, Str id)
```

**属性函数（6 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Value` | `int v` | — |
| `Max` | `int v` | — |
| `Disabled` | `bool v` | — |
| `Color` | `Rgba c` | — |
| `WithSize` | `UiSize s` | — |
| `OnClick` | `Listener fn` | — |

**用法**（摘自 `examples/story/rating.cpp`）

```cpp
            ->Child(component::Rating::New(cx, StrL("rating-1"))
                        ->WithSize(self->toolbar.size)
                        ->Value(self->rating)
                        ->Max(5)
                        ->OnClick(Listen(cx, &SetRating))
                        ->IntoEl());
    StorySectionAdd(def, Div(a)
                             ->FlexRow()
                             ->FlexWrap()
                             ->W(512)
                             ->Gap(16)
                             ->JustifyCenter()
                             ->ItemsCenter()
                             ->Child(defaultContent));
    page->Child(def);

    El* dis = StorySection(cx, "Disabled", nullptr);
    StorySectionBody(dis)->W(480);
    StorySectionAdd(dis,
                    Div(a)
                        ->FlexRow()
                        ->FlexWrap()
```

**源码**：`src/ui/rating.h`

<a id="select"></a>

### `select`

下拉选择：单选/多选、可搜索、分组、空态、自定义触发区与弹层内容。

**构造**

```cpp
Select* Select::New(Ctx* cx, Str id, Entity<SearchableListState> state)
Select* Select::New(Ctx* cx, Str id, Entity<SelectState> state)
```

**属性函数（10 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `AccessibilityLabel` | `Str s` | Set the name a screen reader announces for the select. |
| `TitlePrefix` | `Str s` | — |
| `Empty` | `El* element` | — |
| `Searchable` | `InputState* query, Listener onFocus` | — |
| `ScrollBounce` | `bool v` | Bounce the dropdown list at its vertical boundaries. On by default on iOS, Android and macOS, off elsewhere. |
| `Multiple` | `bool v = true` | Multiple: the list toggles rather than replaces, and the trigger says how many are picked. |
| `OnMouseDownOut` | `Listener fn` | — |
| `TriggerBoundsOut` | `Bounds* bounds` | — |
| `TriggerRefine` | `const Style& style, uint32_t fields` | — |
| `TriggerRefiner` | `ElRefiner value` | — |

**用法**（摘自 `examples/story/select.cpp`）

```cpp
        component::Select::New(cx, Str(id), self->sel[which])->Items(items, n);
    if (which == SelCountry) {
        sel->Sections(gCountrySections, gNCountrySections);
    }
    return sel->W(280)
        ->WithSize(self->toolbar.size)
        ->Disabled(self->disabled)
        ->OnToggle(ListenerArg(toggle, which))
        ->OnClear(ListenerArg(clear, which));
}

// cx.subscribe(&country_select, |_, _, _: &DismissEvent, _| println!(..)):
// the country select logs each time its open menu closes.
static void OnCountryDismissed(SelectStory*, Ctx*, const DismissEvent*) {
    logf("Country select dismissed\n");
}

El* SelectStory::Render(SelectStory* self, Ctx* cx) {
    Arena* a = cx->a;
    const Theme& th = ThemeNow(cx->app);
    if (!self->seeded) {
        self->seeded = true;
```

**源码**：`src/ui/select.h`

<a id="combobox"></a>

### `combobox`

可搜索的下拉选择：输入框里打字即过滤，`ComboboxState` 保存查询与选中项，支持多选、自定义触发区和空态。

**构造**

```cpp
Combobox* Combobox::New(Ctx* cx, Str id, Entity<SearchableListState> state, InputState* query)
Combobox* Combobox::New(Ctx* cx, Str id, Entity<ComboboxState> state)
```

**属性函数（10 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Multiple` | `bool value` | — |
| `Searchable` | `bool value` | — |
| `SearchPlaceholder` | `Str s` | — |
| `Multiple` | `bool v = true` | — |
| `RenderFooter` | `void* data, El* (*fn)(Ctx* cx, void* data)` | — |
| `RenderEmpty` | `void* data, El* (*fn)(Ctx* cx, void* data)` | — |
| `Refine` | `const Style& value, uint32_t fields` | — |
| `Refiner` | `ElRefiner value` | — |
| `MaxSelected` | `int n` | ComboboxState::max_selected, which the Max2 delegate's on_will_change comes to here. |
| `OnQueryFocus` | `Listener fn` | — |

**枚举/外观**

- `ComboboxEventKind`：Change / Confirm

**用法**（摘自 `examples/story/combobox.cpp`）

```cpp
            component::Combobox::New(cx, Str(s.id), self->combo[i])
                ->Items(s.items, s.count)
                ->Placeholder(Str(s.placeholder))
                ->SearchPlaceholder(StrL("Search…"))
                ->CheckIcon(s.checkIcon)
                ->W(280)
                ->OnToggle(ListenerArg(toggle, (int64_t)i))
                ->OnClear(ListenerArg(clear, (int64_t)i));
        if (s.groups) {
            cb->Sections(s.groups, s.nGroups);
        }
        if (s.multiple) {
            cb->Multiple();
        }
        cb->MaxSelected(s.maxSelected);
        if (El* trig = ComboTriggerEl(self, cx, i)) {
            cb->Trigger(trig);
        }
        if (s.footer) {
            // footer(..): a ghost button under the list, full width and
            // left-aligned, which adds whatever the query says.
            cb->Footer(component::Button::New(cx, StrL("add-new"))
```

**源码**：`src/ui/combobox.h`

<a id="color_picker"></a>

### `color_picker`

取色器：预设色板、色相/饱和度/明度滑条、十六进制输入，`OnChange` 回传选中的颜色。

**构造**

```cpp
ColorPicker* ColorPicker::New(Ctx* cx, Str id)
ColorPicker* ColorPicker::New(Ctx* cx, Entity<ColorPickerState> state)
ColorSelect* New(Ctx* cx, Entity<ColorPickerState> state)
```

**属性函数（8 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Label` | `Str s` | — |
| `AccessibilityLabel` | `Str s` | Set the name a screen reader announces, when the visible label is not it. A color picker's name comes from its Label by default; setting this replaces the annou |
| `Icon` | `IconName v` | — |
| `WithSize` | `UiSize s` | — |
| `FeaturedColors` | `const uint32_t* colors, int n` | — |
| `OnChange` | `Listener fn` | — |
| `Refine` | `const Style& s, uint32_t fields` | — |
| `Placeholder` | `Str s` | Set the text shown while no color is selected. Default is the same placeholder as Select. |

**用法**（摘自 `examples/story/color_picker.cpp`）

```cpp
    head->Child(component::ColorPicker::New(cx, self->color)
                    ->WithSize(self->toolbar.size)
                    ->IntoEl());
    card->Child(head);

    // The preview: the color over a muted footer naming its hex.
    El* preview = Div(a)
                      ->FlexCol()
                      ->W(kFill)
                      ->ClipX()
                      ->ClipY()
                      ->Radius(th.radiusLg)
                      ->Border(1, th.border);
    // `rounded_t(radius_lg)`: the content mask is square, so the swatch
    // rounds its own top corners under the border drawn over them.
    preview->Child(Div(a)
                       ->W(kFill)
                       ->H(96)
                       ->Corners(th.radiusLg, th.radiusLg, 0, 0)
                       ->Bg(color));
    El* foot = Div(a)
                   ->FlexRow()
```

**源码**：`src/ui/color_picker.h`

<a id="form"></a>

### `form`

表单布局：`Field` 一行（标签 + 控件 + 说明 + 错误），支持水平/垂直布局、标签宽度、必填标记与整行字段。

**构造**

```cpp
Form* Form::New(Ctx* cx)
```

**属性函数（19 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Child` | `const component::Field& field` | — |
| `Field` | `Str label, El* control` | A label-less field spans the row on its own, the way Rust's `field().label_indent(false)` does. |
| `FieldEl` | `El* label, El* control` | A field with a label the caller built rather than a string. |
| `Required` | `bool v = true` | — |
| `Description` | `Str s` | — |
| `DescriptionEl` | `El* e` | — |
| `SpanAll` | `bool v = true` | — |
| `Visible` | `bool v` | — |
| `LabelIndent` | `bool v` | — |
| `Align` | `FieldAlign v` | — |
| `LabelLayout` | `Axis axis` | Label/control orientation, independent of the field column count. |
| `Horizontal` | `bool v = true` | — |
| `Columns` | `int n` | — |
| `Footer` | `El* content` | Full-width trailing content after the fields. A later call replaces it. |
| `LabelWidth` | `float w` | — |
| `WithSize` | `UiSize v` | — |
| `LabelTextSize` | `float px` | — |
| `v_form` | `Ctx* cx` | — |
| `h_form` | `Ctx* cx` | — |

**枚举/外观**

- `FieldAlign`：Center / Start / End
- `FieldBuilderKind`：None / String / Element

**用法**（摘自 `examples/story/form.cpp`）

```cpp
        component::Form::New(cx)
            ->WithSize(self->toolbar.size)
            ->Horizontal(self->horizontal)
            ->Columns(self->twoColumns ? 2 : 1)
            ->Field(StrL("Name"),
                    component::Input::New(cx, StrL("form-name"), &self->name)
                        ->WithSize(self->toolbar.size)
                        ->Prefix(prefix)
                        ->OnFocus(Listen(cx, &FocusName))
                        ->IntoEl()
                        ->PadL(0))
            ->Field(StrL("Email"),
                    component::Input::New(cx, StrL("form-email"), &self->email)
                        ->WithSize(self->toolbar.size)
                        ->OnFocus(Listen(cx, &FocusEmail))
                        ->IntoEl())
            ->Required()
            ->Field(StrL("Bio"),
                    component::Textarea::New(cx, StrL("form-bio"), &self->bio)
                        ->WithSize(self->toolbar.size)
                        ->Rows(5)
                        ->IntoEl())
```

**源码**：`src/ui/form.h`

## 容器与布局

<a id="group_box"></a>

### `group_box`

带标题的边框容器，用来在页面里划分区块；有三种外观（普通/填充/描边）。

**构造**

```cpp
GroupBox* GroupBox::New(Ctx* cx)
GroupBox* GroupBox::New(Ctx* cx, Str title)
```

**属性函数（18 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Id` | `Str value` | — |
| `Title` | `El* e` | — |
| `Child` | `El* e` | — |
| `Footer` | `El* e` | Shares the title's leading edge, sits 8 px under the surface and reads as small muted text, like a description. |
| `WithVariant` | `GroupBoxVariant value` | — |
| `Normal` | `—` | — |
| `Fill` | `—` | — |
| `Outline` | `—` | — |
| `Filled` | `bool v` | Compatibility spelling retained from the earlier port. |
| `Refine` | `const Style& style, uint32_t fields` | — |
| `TitleStyle` | `const Style& style, uint32_t fields` | — |
| `ContentStyle` | `const Style& style, uint32_t fields` | — |
| `TitleSemibold` | `bool v = true` | — |
| `TitlePadX` | `float px` | — |
| `ContentBg` | `Background c` | — |
| `ContentRadius` | `float px` | — |
| `ContentPad` | `float px` | — |
| `ContentBorder` | `float px` | — |

**枚举/外观**

- `GroupBoxVariant`：Normal / Fill / Outline

**用法**（摘自 `examples/story/group_box.cpp`）

```cpp
        component::GroupBox::New(cx, StrL("Email notifications"));
    static const char* kMail[3] = {"All activity", "Product updates",
                                   "Account activity"};
    static const char* kMailIds[3] = {"all", "news-letter", "account-activity"};
    for (int i = 0; i < 3; i++) {
        mail->Child(component::Checkbox::New(cx, Str(kMailIds[i]))
                        ->Label(Str(kMail[i]))
                        ->Checked(self->email[i])
                        ->OnClick(Listen(cx, &ToggleEmail, i))
                        ->IntoEl());
    }
    mail->Child(component::Button::New(cx, StrL("ok"))
                    ->Primary()
                    ->Label(StrL("Save preferences"))
                    ->IntoEl());
    StorySectionBody(def)->W(512);
    StorySectionAdd(def, mail->IntoEl());
    page->Child(def);

    // Filled: two switch rows and a Save.
    El* filled = StorySection(cx, "Filled", nullptr);
    component::GroupBox* activity =
```

**源码**：`src/ui/group_box.h`

<a id="sidebar"></a>

### `sidebar`

侧边栏：`Sidebar` 容器 + 分组 + 项（图标 + 标签 + 后缀），可折叠（`DefaultOpen`）、可点击展开、带选中态与无障碍标签。

**构造**

```cpp
Sidebar* Sidebar::New(Ctx* cx, Str id)
SidebarMenuItem* New(Ctx* cx, Str label)
SidebarGroup* New(Ctx* cx, Str label)
```

**属性函数（26 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Icon` | `IconName v` | — |
| `Refine` | `const Style& v, uint32_t fields` | — |
| `LabelStyle` | `const Style& v, uint32_t fields` | — |
| `AccessibilityLabel` | `Str v` | — |
| `Active` | `bool v` | — |
| `Disabled` | `bool v` | — |
| `DefaultOpen` | `bool v` | — |
| `ClickToOpen` | `bool v` | — |
| `ClickToToggle` | `bool v` | — |
| `Suffix` | `El* e` | — |
| `Child` | `SidebarMenuItem* item` | — |
| `OnClick` | `Listener fn` | — |
| `ContextMenu` | `PopupMenu* menu` | context_menu(..): the menu a right press on this row opens. |
| `Suffix` | `El* child` | — |
| `Child` | `SidebarMenu* menu` | — |
| `Child` | `SidebarItem item` | — |
| `Collapsed` | `bool v` | — |
| `WithSide` | `Side v` | — |
| `Collapsible` | `SidebarCollapsible v` | — |
| `Collapsible` | `bool v` | — |
| `Header` | `El* e` | — |
| `Header` | `SidebarHeader* e` | — |
| `Footer` | `El* e` | — |
| `Footer` | `SidebarFooter* e` | — |
| `Child` | `SidebarGroup* group` | — |
| `W` | `float px` | — |

**枚举/外观**

- `SidebarCollapsible`：Icon / Offcanvas / None
- `SidebarWrapperKind`：None / Static / Animated

**用法**（摘自 `examples/story/sidebar.cpp`）

```cpp
        component::Sidebar::New(cx, StrL("sidebar-story"))
            ->WithSide(self->rightSide ? Side::Right : Side::Left)
            ->Collapsible(collapsible)
            ->Collapsed(self->collapsed)
            ->W(220)
            ->Header(component::SidebarHeader::New(cx)->Child(header))
            ->Footer(component::SidebarFooter::New(cx)->Child(user))
            ->Child(component::SidebarGroup::New(cx, StrL("Platform"))
                        ->Child(platform))
            ->Child(component::SidebarGroup::New(cx, StrL("Projects"))
                        ->Suffix(component::Button::New(cx, StrL("new-project"))
                                     ->Ghost()
                                     ->WithSize(UiSize::XSmall)
                                     ->Icon(IconName::Plus)
                                     ->Tooltip(StrL("New Project"))
                                     ->IntoEl())
                        ->Child(projects))
            ->IntoEl();
    if (self->rightSide) {
        frame->FlexRowReverse();
    }
    frame->Child(sidebar);
```

**源码**：`src/ui/sidebar.h`

<a id="sheet"></a>

### `sheet`

侧边滑出面板：从左/右/上/下滑出，可调大小（`Resizable`）、带遮罩与关闭回调，常用来放设置或详情。

**构造**

```cpp
（本组件没有自己的 New，通过子类型或静态函数构造，见属性表）
```

**属性函数（12 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Title` | `Str s` | — |
| `Title` | `El* e` | — |
| `Placement` | `SheetPlacement p` | — |
| `Size` | `float px` | — |
| `Resizable` | `bool v = true` | — |
| `Overlay` | `bool v` | — |
| `OverlayClosable` | `bool v = true` | — |
| `Open` | `bool v` | — |
| `Body` | `El* e` | — |
| `Footer` | `El* e` | — |
| `Scroll` | `int id, float y, Listener fn` | — |
| `OnClose` | `Listener fn` | — |

**枚举/外观**

- `SheetPlacement`：Left / Top / Right / Bottom

**用法**（摘自 `examples/story/sheet.cpp`）

```cpp
            component::Sheet::New(cx)
                ->Open(true)
                ->Title(self->open == SheetScrollable ? StrL("Scrollable Sheet")
                                                      : StrL("Sheet Title"))
                ->Placement(placement)
                // open_sheet_at: 400 along a side, 540 top or bottom. The
                // scrollable one asks for nothing and keeps the default.
                ->Size(self->open == SheetScrollable ? 350.f
                       : (placement == component::SheetPlacement::Left ||
                          placement == component::SheetPlacement::Right)
                           ? 400.f
                           : 540.f)
                ->Overlay(self->overlay)
                ->OverlayClosable(self->overlayClosable)
                ->Body(body)
                ->Scroll(7, self->sheetScrollY, Listen(cx, &OnSheetScroll))
                ->OnClose(Listen(cx, &CloseSheet));
        if (footer) {
            sheet->Footer(footer);
        }
        page->Child(sheet->IntoEl(size));
    }
```

**源码**：`src/ui/sheet.h`

<a id="resizable"></a>

### `resizable`

可拖拽分割的两栏：水平或垂直，`RenderResizeHandle` 可自定义拖拽手柄。

Rust 原版说明：What this design system paints inside a resize handle.  Base owns the band, the cursor and the drag; everything here is appearance. A divider rests as the same hairline it has always been, and answers the pointer with a pill that grows and solidifies as the pointer engages it: available, held, being dragged.

**构造**

```cpp
（本组件没有自己的 New，通过子类型或静态函数构造，见属性表）
```

**属性函数（1 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `RenderResizeHandle` | `void* user, const ResizeHandleContext* handle, Ctx* cx` | render_resize_handle: the hairline, and the indicator riding on it. |

**用法**（摘自 `examples/story/resizable.cpp`）

```cpp
        component::Resizable::New(cx, StrL("rz-nested-top"))
            ->H(264)
            // None of these calls `flex_none`, so each of them keeps a size
            // of its own *and* takes its share of the line: that is what
            // `Flex()` says here, and what leaves the two sized panels
            // shrunk against a centre that started from the whole width.
            ->Panel(PanelBox(cx, "Left (120px .. 300px)"), 150, 120, 300)
            ->Flex()
            ->Grow(PanelBox(cx, "Center"))
            ->Panel(PanelBox(cx, "Right"), 300)
            ->Flex()
            ->IntoEl();
    El* nestedBox =
        component::Resizable::New(cx, StrL("rz-nested"), {}, Axis::Vertical)
            ->H(600)
            // The inner group is a plain child of the outer one, so
            // it is a panel with no size of its own — not the 264
            // this used to declare.
            ->Grow(topRow)
            ->Grow(PanelBox(cx, "Center"))
            // The label says 150; `size_range` says `Pixels::MAX`,
            // and the range is what the drag obeys.
```

**源码**：`src/ui/resizable.h`

<a id="scroll"></a>

### `scroll`

滚动容器（`Scrollable`）：`ScrollY`/`ScrollX` 记录偏移，`Axis` 指定方向，可配滚动条（自动/常显/隐藏）、回弹与滚动回调。

**构造**

```cpp
Scrollable* New(Ctx* cx)
Scrollable* New(Ctx* cx, Str id)
Scrollable* New(Ctx* cx, El* element, ScrollAxis axis = ScrollAxis::Both)
```

**属性函数（13 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Id` | `Str v` | — |
| `Child` | `El* e` | — |
| `ScrollY` | `float v` | — |
| `ScrollX` | `float v` | — |
| `Axis` | `ScrollAxis v` | — |
| `Placement` | `ScrollbarPlacement v` | — |
| `Mode` | `ScrollbarMode v` | — |
| `H` | `float v` | — |
| `OnScroll` | `Listener fn` | — |
| `ScrollBounce` | `bool v` | Bounce at the vertical boundaries. On by default on iOS, Android and macOS, off elsewhere. |
| `OverflowScrollbar` | `Ctx* cx, El* element` | — |
| `OverflowXScrollbar` | `Ctx* cx, El* element` | — |
| `OverflowYScrollbar` | `Ctx* cx, El* element` | — |

**源码**：`src/ui/scroll.h`

<a id="collapsible"></a>

### `collapsible`

单个可折叠区域：`Trigger` 是标题行，`Child`/`Content` 是展开区，`Open` 控制初始状态，带展开动画。

**构造**

```cpp
Collapsible* Collapsible::New(Ctx* cx)
```

**属性函数（7 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `W` | `float v` | — |
| `Gap` | `float v` | — |
| `Open` | `bool v` | — |
| `MotionId` | `Str id` | — |
| `Trigger` | `El* e` | — |
| `Child` | `El* e` | — |
| `Content` | `El* e` | — |

**用法**（摘自 `examples/story/collapsible.cpp`）

```cpp
    StorySectionAdd(basic, component::Collapsible::New(cx)
                               ->W(kFill)
                               ->Gap(8)
                               ->Open(self->open[CollOrder])
                               ->Trigger(Div(a)
                                             ->FlexCol()
                                             ->W(kFill)
                                             ->Gap(8)
                                             ->Child(orderHead)
                                             ->Child(status))
                               ->Content(orderBody)
                               ->IntoEl());
    page->Child(basic);

    El* row =
        CollSection(cx, "Row trigger",
                    "The whole row is the trigger, as used by FAQ entries.");
    El* faqTrig =
        Div(a)
            ->FlexRow()
            ->W(kFill)
            ->ItemsCenter()
```

**源码**：`src/ui/collapsible.h`

<a id="accordion"></a>

### `accordion`

可折叠的分组面板：`Accordion` 是容器，`AccordionItem` 是每一项（标题行 + 内容区）。单项默认展开/收起，可以配置为一次只展开一项。

**构造**

```cpp
Accordion* Accordion::New(Ctx* cx, Str id)
AccordionItem* New(Ctx* cx)
```

**属性函数（14 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Title` | `El* t` | — |
| `Title` | `Str s` | — |
| `Icon` | `IconName i` | — |
| `Open` | `bool v` | — |
| `Disabled` | `bool v` | — |
| `Child` | `El* c` | — |
| `Child` | `Str s` | — |
| `TitleStyle` | `const AccordionStyle& s` | — |
| `ContentStyle` | `const AccordionStyle& s` | — |
| `WithSize` | `UiSize s` | — |
| `Multiple` | `bool v` | — |
| `Bordered` | `bool v` | — |
| `Item` | `AccordionItem* it` | — |
| `OnToggle` | `Listener fn` | — |

**用法**（摘自 `examples/story/accordion.cpp`）

```cpp
    component::Accordion* acc = component::Accordion::New(cx, StrL("test"))
                                    ->Multiple(self->options.multiple)
                                    ->Bordered(self->options.bordered)
                                    ->Disabled(self->options.disabled)
                                    ->WithSize(self->toolbar.size)
                                    ->OnToggle(Listen(cx, &OnAccDefault));
    for (int i = 0; i < 3; i++) {
        component::AccordionItem* it = component::AccordionItem::New(cx)
                                           ->Open(self->accordionOpen[i])
                                           ->Title(Str(titles[i]));
        if (self->options.icon) {
            it->Icon(icons[i]);
        }
        if (i == 1) {
            it->Child(body1);
        } else {
            it->Child(Str(bodies[i]));
        }
        acc->Item(it);
    }
    acc->Item(component::AccordionItem::New(cx)
                  ->Title(StrL("Disabled item"))
```

**源码**：`src/ui/accordion.h`

<a id="carousel"></a>

### `carousel`

轮播。`CarouselState` 保存当前页和自动播放配置，`Carousel` 是视口，`CarouselContent` 提供内容，左右箭头和圆点在悬停时出现。

Rust 原版说明：The pointer and wheel event surface used by [`super::CarouselContent`].  The mask is deliberately a sibling of the scrolled content.  A mask nested inside the content would receive the content's scroll offset and would stop covering the viewport after the first scroll.

**构造**

```cpp
Carousel* Carousel::New(Ctx* cx, Str id, Entity<CarouselState> state)
CarouselContent* New(Ctx* cx, Entity<CarouselState> state)
CarouselItem* New(Ctx* cx, Str id, int index, Entity<CarouselState> state)
```

**属性函数（6 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `AccessibilityLabel` | `Str value` | — |
| `FocusRing` | `bool enabled` | — |
| `Child` | `El* child` | — |
| `Refine` | `const Style& value, uint32_t fields` | — |
| `TrackStyle` | `const Style& value, uint32_t fields` | — |
| `WithSize` | `UiSize value` | — |

**源码**：`src/ui/carousel.h`

<a id="dock"></a>

### `dock`

可停靠面板布局：`DockArea` 是根，内部是分割（split）+ 标签页（tab）+ 面板，支持拖拽停靠、最大化、浮动。

Rust 原版说明：The gpui-component appearance for the dock.  The layout tree, the persisted schema, the drag geometry, the active-panel state machine and the container entities all live in [`gpui_base::dock`]. This module is the skin over them: it re-exports the types a consumer needs, adds the presentation half of the panel traits (see [`panel`]), and implements base's two renderer traits.  ```ignore let area = 

**构造**

```cpp
DragPanelPreview* New(Ctx* cx, const PanelView* panel)
DockArea* New(Ctx* cx, Str id, Entity<DockState> state)
```

**属性函数（3 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Of` | `const PanelView* panel` | — |
| `DockInvalidPanelRender` | `Ctx* cx, void* data` | InvalidPanel::render: what stands in for a panel a saved layout names and the registry cannot build. Hand it to DockLoad. The type name is logged when the place |
| `WithSkin` | `const DockSkin* value` | — |

**源码**：`src/ui/dock.h`

<a id="tab"></a>

### `tab`

标签页：`Tabs` 容器 + `Tab` 项，两种外观（下划线 / 胶囊），可带图标、前缀后缀、禁用与选中态。

**构造**

```cpp
Tab* Tab::New(Ctx* cx)
Tab* Tab::New(Ctx* cx, Str label)
TabBar* New(Ctx* cx)
```

**属性函数（41 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Label` | `Str value` | — |
| `AriaLabel` | `Str value` | — |
| `Icon` | `IconName value` | — |
| `Prefix` | `El* value` | — |
| `Suffix` | `El* value` | — |
| `Child` | `El* value` | — |
| `Disabled` | `bool value = true` | — |
| `Selected` | `bool value = true` | — |
| `OnClick` | `Listener value` | — |
| `WithVariant` | `TabVariant value` | — |
| `Outline` | `—` | — |
| `Pill` | `—` | — |
| `Segmented` | `—` | — |
| `Underline` | `—` | — |
| `Folder` | `—` | — |
| `WithSize` | `UiSize value` | — |
| `Flex1` | `—` | — |
| `MaxWidth` | `float value` | — |
| `TabBarPrefix` | `bool value` | — |
| `Refine` | `const Style& value, uint32_t fields` | — |
| `Child` | `component::Tab* child` | — |
| `Child` | `Str label` | — |
| `Tab` | `Str label` | — |
| `Tab` | `Str label, IconName icon, bool disabled = false` | — |
| `AriaLabel` | `Str label` | `Tab::aria_label`, applied to the tab most recently added. |
| `Disabled` | `int ix, bool v = true` | — |
| `Selected` | `int i` | — |
| `OnChange` | `Listener fn` | — |
| `OnClick` | `Listener fn` | — |
| `Variant` | `TabVariant v` | — |
| `WithVariant` | `TabVariant v` | — |
| `Size` | `UiSize v` | — |
| `WithSize` | `UiSize v` | — |
| `MaxWidth` | `float v` | — |
| `W` | `float v` | TabBar has no width of its own in Rust: it is as wide as its tabs unless the caller says `.w_full()` or `.w_64()`. A bar that fills is also what makes `Tab::fle |
| `WFill` | `—` | — |
| `Prefix` | `El* e` | — |
| `Suffix` | `El* e` | — |
| `LastEmptySpace` | `El* e` | — |
| `Menu` | `bool v = true` | — |
| `TrackScroll` | `int scrollKey, float offset, Listener fn` | ScrollHandle projection: the owning view supplies the retained offset and listener exactly as it does for every other scroll element here. Clicking a tab scroll |

**枚举/外观**

- `TabVariant`：Tab / Outline / Pill / Segmented / Underline / Folder

**源码**：`src/ui/tab.h`

<a id="toolbar"></a>

### `toolbar`

工具栏容器：把按钮、输入框按组横排，可设间距、尺寸与禁用整组。

**构造**

```cpp
Toolbar* Toolbar::New(Ctx* cx, Str id)
ToolbarGroup* New(Ctx* cx, Str id)
```

**属性函数（6 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Label` | `Str value` | — |
| `Gap` | `float value` | Styled's gap: the spacing between the group's items. |
| `Content` | `El* content` | Non-sized content. |
| `WithSize` | `UiSize value` | — |
| `Disabled` | `bool value` | Disable the roving keyboard navigation. Hosted controls are disabled by their owner. |
| `Contents` | `El* const* contents, int count` | — |

**用法**（摘自 `examples/story/toolbar.cpp`）

```cpp
        component::Toolbar::New(cx, StrL("default-toolbar"))
            ->WithSize(self->size)
            ->Disabled(off);
    bar->Child(component::ToolbarGroup::New(cx, StrL("document-group"))
                   ->Label(StrL("Document"))
                   ->Gap(4)
                   ->Child(component::Button::New(cx, StrL("new-document"))
                               ->Icon(IconName::Plus)
                               ->Label(StrL("New"))
                               ->Disabled(off))
                   ->Child(component::Button::New(cx, StrL("save-document"))
                               ->Icon(component::ButtonIcon::New(
                                   cx, component::Icon::Empty(cx)
                                           ->Path(StrL("icons/save.svg"))))
                               ->Label(StrL("Save"))
                               ->Disabled(off)));
    bar->Content(VerticalRule(cx));
    bar->Child(
        component::ToolbarGroup::New(cx, StrL("history-group"))
            ->Label(StrL("History"))
            ->Gap(4)
            ->Child(IconButton(cx, "undo", IconName::Undo2, "Undo", off))
```

**源码**：`src/ui/toolbar.h`

<a id="setting"></a>

### `setting`

设置页：`SettingPage` → `SettingSection` → `SettingItem` 三层，每项是“标题 + 描述 + 右侧控件”，内置开关/复选框/输入/下拉等字段类型。

**构造**

```cpp
SettingSection* New(Ctx* cx, Str heading)
Settings* New(Ctx* cx, Str id, Entity<SettingsState> state = {})
```

**属性函数（26 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Page` | `const SettingPage& page` | — |
| `Pages` | `const SettingPage* values, int count` | — |
| `Section` | `const SettingSection& section` | — |
| `Section` | `Str heading` | Fluent page builders can start a section before adding its pages. |
| `EndSection` | `—` | — |
| `GroupFooter` | `El* footer` | SettingGroup::footer, on the group last added: below and outside its surface, in small muted text. It follows the group's search visibility and matches no query |
| `GroupVariant` | `GroupBoxVariant variant` | SettingGroup::variant, on the group last added: GroupBoxVariant::Normal presents its items directly, without the card a bordered default draws. |
| `Item` | `Str title, Str description, El* control = nullptr` | — |
| `ElementItem` | `El* content` | SettingItem::render: an item that is only `content`, as wide as the group. Keywords, Disabled and Resettable apply to it as to any item. |
| `DescriptionEl` | `El* e` | description(markdown(..)): the item last added shows `e` as its description; its Str description stays what the search matches. |
| `FieldElement` | `SettingFieldElement element` | — |
| `FieldWidth` | `float v` | The width of the field built above; 0 is the layout's own. |
| `PageResettable` | `bool v` | SettingPage::resettable, on the page last added. |
| `PageDefaultOpen` | `bool v` | SettingPage::default_open, on the page last added. |
| `PageTitleSuffix` | `El* e` | SettingPage::title_suffix, on the page just declared. |
| `Keyword` | `Str keyword` | — |
| `Disabled` | `bool v = true` | — |
| `Resettable` | `bool dirty, Listener onReset` | — |
| `Layout` | `Axis axis` | — |
| `SidebarWidth` | `float v` | — |
| `SidebarSizeRange` | `float minWidth, float maxWidth` | — |
| `WithSize` | `UiSize value` | — |
| `DefaultSelectedIndex` | `SelectIndex value` | — |
| `H` | `float v` | — |
| `WithGroupVariant` | `GroupBoxVariant v` | — |
| `Bordered` | `bool v` | Compatibility spelling: true is WithGroupVariant(Outline), false Normal. |

**枚举/外观**

- `SettingFieldType`：Element / Switch / Checkbox / Input / NumberInput / Dropdown

**源码**：`src/ui/setting.h`

## 浮层与菜单

<a id="dialog"></a>

### `dialog`

模态对话框。`Dialog` 是容器：`Title`/`Description`/`Child` 是内容，`OkText`/`OkVariant`/`OnOk` 配主按钮，`CancelText`/`OnCancel` 配次按钮；打开时插入焦点陷阱、点击遮罩关闭（可关）。

**构造**

```cpp
Dialog* Dialog::New(Ctx* cx)
DialogContent* New(Ctx* cx)
DialogHeader* New(Ctx* cx)
```

**属性函数（71 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `OkText` | `Str value` | — |
| `OkVariant` | `ButtonVariant value` | — |
| `CancelText` | `Str value` | — |
| `CancelVariant` | `ButtonVariant value` | — |
| `ShowCancel` | `bool value = true` | — |
| `OnOk` | `Listener value` | — |
| `OnCancel` | `Listener value` | — |
| `OnClose` | `Listener value` | — |
| `Child` | `El* child` | — |
| `Trigger` | `Button* button` | trigger(build): the supplied button gets the accessible name "Close" and cancel activation, and the wrapper stops handling clicks itself. The caller supplies on |
| `Title` | `Str s` | — |
| `Description` | `Str s` | — |
| `Open` | `bool v` | — |
| `Body` | `El* e` | — |
| `Surface` | `El* e` | — |
| `W` | `float px` | — |
| `H` | `float px` | — |
| `MarginTop` | `float px` | — |
| `Centered` | `—` | Centers the dialog vertically, whatever its height, in place of MarginTop. |
| `Entrance` | `DialogEntrance value` | — |
| `Overlay` | `bool v` | — |
| `OverlayClosable` | `bool v` | — |
| `Keyboard` | `bool v` | — |
| `Layer` | `int ix` | — |
| `Radius` | `float px` | — |
| `Bg` | `Background color` | — |
| `Fg` | `Rgba color` | — |
| `Icon` | `IconName n, Rgba color, float size = 16` | — |
| `HeaderCentered` | `bool v = true` | — |
| `OkText` | `Str s` | — |
| `CancelText` | `Str s` | — |
| `CancelVariant` | `ButtonVariant v` | — |
| `OkVariant` | `ButtonVariant v, bool outline = false` | — |
| `ShowCancel` | `bool v` | — |
| `ButtonProps` | `const DialogButtonProps& value` | Overrides only the fields `value` sets; the call order does not matter. |
| `Confirm` | `—` | AlertDialog::confirm(): the standard OK / Cancel pair. |
| `CloseButton` | `bool v = true` | — |
| `Footer` | `El* e` | — |
| `FooterVertical` | `bool v = true` | — |
| `FooterStretch` | `bool v = true` | — |
| `FooterMuted` | `bool v = true` | — |
| `FooterDivider` | `bool v = true` | — |
| `OnClose` | `Listener fn` | — |
| `OnCancel` | `Listener fn` | — |
| `OnOk` | `Listener fn` | — |
| `Header` | `—` | — |
| `Actions` | `—` | — |
| `Title` | `Str value` | — |
| `Description` | `Str value` | — |
| `Open` | `bool value` | — |
| `Body` | `El* value` | — |
| `Surface` | `El* value` | — |
| `W` | `float value` | — |
| `H` | `float value` | — |
| `MarginTop` | `float value` | Overrides the tenth-of-the-viewport top offset on the alert surface. |
| `Overlay` | `bool value` | — |
| `Keyboard` | `bool value` | — |
| `Layer` | `int value` | — |
| `Radius` | `float value` | — |
| `Bg` | `Background value` | — |
| `Fg` | `Rgba value` | — |
| `Icon` | `IconName value, Rgba color, float size = 16` | — |
| `HeaderCentered` | `bool value = true` | — |
| `OkVariant` | `ButtonVariant value, bool outline = false` | — |
| `ShowCancel` | `bool value` | — |
| `CloseButton` | `bool value = true` | — |
| `Footer` | `El* value` | — |
| `FooterVertical` | `bool value = true` | — |
| `FooterStretch` | `bool value = true` | — |
| `FooterMuted` | `bool value = true` | — |
| `FooterDivider` | `bool value = true` | — |

**枚举/外观**

- `DialogEntrance`：SlideDown / Fade / FadeSlide / None

**用法**（摘自 `examples/story/dialog.cpp`）

```cpp
    return component::Dialog::New(cx)
        ->Open(true)
        ->Entrance(self->entrance)
        ->OnClose(close)
        ->OnCancel(close)
        ->OnOk(close);
}

static void AddDialog(El* section, component::Dialog* dialog, Ctx* cx) {
    section->Child(dialog->IntoEl(WindowSize(cx->win)));
}

static El* DialogTableCell(Ctx* cx, void*, int row, int col) {
    const Theme& th = ThemeNow(cx->app);
    switch (col) {
        case 0:
            return StoryTxt(cx, StoryFmt(cx, "%d", row), 16, th.foreground)
                ->LineHeight(1.f);
        case 1:
            return StoryTxt(cx, StoryFmt(cx, "User %d", row), 16, th.foreground)
                ->LineHeight(1.f);
        case 2:
```

**源码**：`src/ui/dialog.h`

<a id="alert"></a>

### `alert`

页内提示条。四种语气（信息/成功/警告/错误）决定配色与图标，可选标题、描述和关闭按钮；比 dialog 轻，用于页面内的状态说明。

**构造**

```cpp
Alert* Alert::New(Ctx* cx, Str id, Str message)
```

**属性函数（12 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Info` | `Ctx* cx, Str id, Str message` | — |
| `Success` | `Ctx* cx, Str id, Str message` | — |
| `Warning` | `Ctx* cx, Str id, Str message` | — |
| `Error` | `Ctx* cx, Str id, Str message` | — |
| `Title` | `Str s` | — |
| `Icon` | `IconName n` | — |
| `Markdown` | `bool v = true` | — |
| `Content` | `El* e` | — |
| `Banner` | `—` | — |
| `Visible` | `bool v` | — |
| `OnClose` | `Listener fn` | — |
| `WithSize` | `UiSize s` | — |

**枚举/外观**

- `AlertVariant`：Default / Info / Success / Warning / Error

**用法**（摘自 `examples/story/alert.cpp`）

```cpp
                    (component::Alert::New(
                         cx, StrL("alert-default"),
                         StrL("Your workspace is ready for the team.\n"
                              "- **12 members** have access\n"
                              "- Billing remains with the workspace owner"))
                         ->Markdown()
                         ->WithSize(size)
                         ->Title(StrL("Workspace settings saved"))
                         ->IntoEl()));
    page->Child(def);

    El* vars = AlertSection(cx, "Variants",
                            "Info, success, warning, and error states.");
    El* col = Div(a)->FlexCol()->Gap(12)->W(kFill);
    col->Child(
        component::Alert::Info(cx, StrL("info1"),
                               StrL("Maintenance starts Friday at 22:00 UTC."))
            ->WithSize(size)
            ->Title(StrL("Scheduled maintenance"))
            ->OnClose(Listen(cx, &InfoClosed))
            ->IntoEl());
    col->Child(
```

**源码**：`src/ui/alert.h`

<a id="popover"></a>

### `popover`

点击触发的浮层：`Trigger` 是触发元素，`Content`/`ContentBuilder` 是浮层内容，带锚点定位（上下左右自动翻转）、外部点击关闭与打开动画。

**构造**

```cpp
Popover* Popover::New(Ctx* cx, Str id)
```

**属性函数（19 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `PopoverSurface` | `Ctx* cx, El* e` | styled.rs `popover_style`: the one surface every popup shares — Popover, PopupMenu, Select, Combobox, DatePicker and the editor's hover and completion popovers  |
| `DropdownOpen` | `Ctx* cx, El* surface, uint32_t key` | `animate_dropdown_open`: the shared open motion for Select, Combobox, DatePicker and the menus. Over 150 ms the surface fades up from nothing while sliding the  |
| `DropdownPlaceContent` | `El* content, float gap = 4` | `dropdown_positioner`: where a dropdown surface goes, which is the one place upstream reaches for `Positioner::side` rather than the corner placement every othe |
| `Trigger` | `El* e` | — |
| `Trigger` | `component::Button* triggerBtn` | — |
| `Content` | `El* e` | — |
| `ContentBuilder` | `El* (*fn)(void* user, Ctx* cx), void* user` | — |
| `Appearance` | `bool v` | child(..): another child of the surface, after the content. appearance(false): no popover_style or padding on the surface, and no ring around the arrow. |
| `RefineWith` | `ElRefiner r` | Styled: refine the surface's `fields` from `s` (its width, padding, gap, text size, background ...). A background set here is also what the arrow fills with. A  |
| `Open` | `bool v` | — |
| `DefaultOpen` | `bool v` | — |
| `Button` | `MouseButton b` | — |
| `Anchor` | `PopupAnchor v` | — |
| `Offset` | `float v` | Gap from the trigger to the surface (or arrow tip), default 0.25rem. Preserves the anchor and does not enable automatic flipping. |
| `Arrow` | `bool v` | Show an arrow pointing toward the trigger. Follows the anchor, with its base inset to avoid rounded corners, and uses the background Refine set, falling back to |
| `OverlayClosable` | `bool v` | — |
| `OnOpenChange` | `Listener fn` | Receives PopoverOpenChangeEvent with the new state for both opening and closing, matching Rust's on_open_change surface. |
| `OnClose` | `Listener fn` | What escape runs on a controlled popover, whose open flag is the caller's. Kept for source compatibility; OnOpenChange is the faithful two-direction surface. |
| `TriggerStyle` | `const Style& s, uint32_t fields` | trigger_style: style the trigger container — the element laid out in the parent and measured to anchor the popup — so this is where a full width or flex_1 goes  |

**用法**（摘自 `examples/story/popover.cpp`）

```cpp
        def, component::Popover::New(cx, StrL("popover-0"))
                 ->Refine(defStyle, StyleFieldMaxWidth | StyleFieldGap |
                                        StyleFieldFontSize | StyleFieldWidth)
                 ->Trigger(PopTrigger(cx, "btn", "Popover"))
                 ->Child(PopText(cx, "Hello, this is a Popover."))
                 ->Child(component::Separator::Horizontal(cx)->IntoEl())
                 ->Child(PopText(cx,
                                 "You can put any content here, including "
                                 "text,buttons, forms, and more."))
                 ->IntoEl());
    // No .text_sm() on this one, so its text is the theme's own size.
    StorySectionAdd(
        def, component::Popover::New(cx, StrL("default-open-popover"))
                 ->DefaultOpen(true)
                 ->Trigger(PopTrigger(cx, "default-open-btn", "Default Open"))
                 ->Child(StoryTxt(cx,
                                  StrL("This popover is open by default when "
                                       "first rendered."),
                                  16, th.popoverFg)
                             ->Wrap())
                 ->IntoEl());
    page->Child(def);
```

**源码**：`src/ui/popover.h`

<a id="hover_card"></a>

### `hover_card`

悬停弹出的富内容卡片：`Trigger` 是触发元素，`Content` 是浮层内容，可配置打开/关闭延迟与锚点。

**构造**

```cpp
HoverCard* HoverCard::New(Ctx* cx)
HoverCard* HoverCard::New(Ctx* cx, Str id)
```

**属性函数（9 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Trigger` | `El* e` | — |
| `Content` | `El* e` | — |
| `ContentBuilder` | `El* (*fn)(void* user, Ctx* cx), void* user` | — |
| `Open` | `bool v` | — |
| `OpenDelay` | `int ms` | — |
| `CloseDelay` | `int ms` | — |
| `OnOpenChange` | `Listener fn` | — |
| `Anchor` | `HoverCardAnchor a` | — |
| `TriggerStyle` | `const Style& s, uint32_t fields` | trigger_style: where w_full or flex_1 goes so the trigger fills its slot. Only the fields in `fields` apply. Styled on the card still styles content. |

**用法**（摘自 `examples/story/hover_card.cpp`）

```cpp
                    component::HoverCard::New(cx, StrL("hc-default-card"))
                        ->Trigger(defTrig)
                        ->Content(defOpen ? Card(cx, "This is a hover card",
                                                 "You can display rich content "
                                                 "when hovering over a "
                                                 "trigger element.")
                                          : nullptr)
                        ->IntoEl());
    page->Child(def);

    El* rich = StorySection(
        cx, "Rich Content",
        "Cards can contain avatars, typography, and structured details.");
    StorySectionBody(rich)->W(520);
    // h_flex() has no gap. The spaces live in the literals.
    El* richRow = Div(a)->FlexRow()->ItemsCenter();
    richRow->Child(StoryTxt(cx, StrL("Hover over "), 16, th.foreground));
    bool richOpen = Showing(cx, StrL("hc-rich-card"));
    El* link = Trig(component::Link::New(cx, StrL("user-profile-link"))
                        ->Text(StrL("@huacnlee"))
                        ->IntoEl(),
                    StrL("hc-rich"));
```

**源码**：`src/ui/hover_card.h`

<a id="tooltip"></a>

### `tooltip`

悬停提示：单行文本或富内容，锚定在元素上，靠近屏幕边缘时自动翻转，可设延迟与最大宽度。

**构造**

```cpp
Tooltip* Tooltip::New(Ctx* cx, Str text)
```

**属性函数（1 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `MaxW` | `float value` | — |

**用法**（摘自 `examples/link_tooltip.cpp`）

```cpp
        return component::Tooltip::New(cx, url)->MaxW(Rems(cx, 32.f))->IntoEl();
    }

    static El* Render(LinkTooltipExample* self, Ctx* cx) {
        const Theme& theme = ThemeNow(cx->app);
        TextView* text = TextView::New(cx, self->text)->Selectable(true);
        if (self->showPreview) {
            text->LinkTooltip(&Preview);
        }
        return Div(cx->a)
            ->SizeFull()
            ->Pad(Rems(cx, 1.5f))
            ->Bg(theme.tokens.background)
            ->Fg(theme.foreground)
            ->Child(text->IntoEl()->W(kFill));
    }
};

int GpuiMain(int argc, char** argv) {
    App* app = AppNew();
    component::Init(app);
    auto view = EntityNew<LinkTooltipExample>(app);
```

**源码**：`src/ui/tooltip.h`

<a id="menu"></a>

### `menu`

下拉菜单（`PopupMenu`）：`Menu` 一行、`MenuWithCheck` 带勾选、`MenuWithKbd` 带快捷键、`MenuWithAction` 绑定 action，支持分隔符、子菜单、禁用项与图标。

**构造**

```cpp
PopupMenu* New(Ctx* cx, Str id)
PopupMenu* New(Ctx* cx, Str id, Entity<PopupMenuState> state)
DropdownMenu* New(Ctx* cx, Str id)
```

**属性函数（32 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Menu` | `Str label, IconName icon = IconName::None` | — |
| `Menu` | `Str label, component::Icon* icon` | The same row with an Icon in its slot — a path or `Data` icon. |
| `MenuWithCheck` | `Str label, bool checked` | — |
| `MenuWithKbd` | `Str label, Str kbd` | — |
| `MenuWithAction` | `Str label, uint32_t action, int64_t arg = 0` | `menu(label, action)`: choosing the row dispatches the action, and the shortcut shown beside it is whatever the keymap has bound to it — so the hint cannot drif |
| `Action` | `uint32_t action, int64_t arg = 0` | Applies to the last row added, for the builders that add one first. |
| `OnClick` | `Listener l` | Applies to the last row added: PopupMenuItem::on_click. |
| `Link` | `Str label, Str href, IconName icon = IconName::None` | — |
| `Separator` | `—` | — |
| `Label` | `Str label` | — |
| `Element` | `El* el` | — |
| `Submenu` | `Str label, PopupMenu* menu` | — |
| `Disabled` | `bool v` | Applies to the last row added. |
| `Checked` | `bool v` | — |
| `Icon` | `IconName v` | — |
| `Kbd` | `Str v` | — |
| `WithSize` | `UiSize s` | — |
| `MinW` | `float v` | — |
| `MaxH` | `float v` | — |
| `MaxW` | `float v` | — |
| `Scrollable` | `bool v = true` | — |
| `CheckSide` | `Side s` | — |
| `ActionContext` | `const char* ctx` | — |
| `ExternalLinkIcon` | `bool v` | — |
| `Trigger` | `El* e` | — |
| `Menu` | `PopupMenu* m` | — |
| `AnchorRight` | `bool v = true` | — |
| `AnchorAbove` | `bool v = true` | — |
| `Anchor` | `gpui::Anchor value` | — |
| `Child` | `El* e` | — |
| `Wrap` | `Ctx* cx, Str id, El* child, PopupMenu* menu` | — |
| `Menu` | `Str title, PopupMenu* menu` | — |

**枚举/外观**

- `PopupMenuItem`：Item / Separator / Label / ElementItem / Submenu

**源码**：`src/ui/menu.h`

<a id="native_menu"></a>

### `native_menu`

系统原生菜单：macOS 顶栏、Windows 窗口菜单；没有原生菜单的平台用 `NativeMenuFallback` 在窗口内画一份等价菜单。

Rust 原版说明：A menu rendered natively by the operating system.  Unlike [`crate::menu::PopupMenu`], which is drawn by GPUI and therefore clipped to the window bounds, [`NativeMenu`] is rendered by the OS. It can extend beyond the window — useful for small windows where a GPUI-drawn popup menu would otherwise be cut off.  Items carry a GPUI [`Action`], dispatched via [`Window::dispatch_action`] when selected — t

**构造**

```cpp
NativeMenu* NativeMenu::New(Ctx* cx)
```

**属性函数（9 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Menu` | `Str label, int64_t id` | — |
| `MenuWithCheck` | `Str label, bool checked, int64_t id` | — |
| `MenuWithIcon` | `Str label, IconName icon, int64_t id` | — |
| `MenuWithIcon` | `Str label, component::Icon* icon, int64_t id` | menu_with_icon(label, impl Into<Icon>, action): a path or `Data` icon. Icons created with `Icon::Data` use their SVG bytes directly, without an asset lookup. |
| `Separator` | `—` | — |
| `Submenu` | `Str label, NativeMenu* menu` | — |
| `OnSelect` | `Listener l` | — |
| `NativeMenuFallbackOf` | `Window* win` | The window's overlay, created on first ask; null only for a null window. |
| `NativeMenuFallbackOverlay` | `Ctx* cx` | FallbackMenuOverlay::render, which Root mounts above the page; null when nothing is open. |

**枚举/外观**

- `NativeMenuItemKind`：Item / Separator / Submenu

**用法**（摘自 `examples/story/native_menu.cpp`）

```cpp
    component::NativeMenu* more = component::NativeMenu::New(cx)
                                      ->Menu(StrL("project-c"), NmProjectC)
                                      ->Menu(StrL("project-d"), NmProjectD);
    component::NativeMenu* recent = component::NativeMenu::New(cx)
                                        ->Menu(StrL("project-a"), NmProjectA)
                                        ->Menu(StrL("project-b"), NmProjectB)
                                        ->Separator()
                                        ->Submenu(StrL("More"), more);
    return component::NativeMenu::New(cx)
        ->Menu(StrL("Cut"), NmCut)
        ->Menu(StrL("Copy"), NmCopy)
        ->Menu(StrL("Paste"), NmPaste)
        ->Separator()
        ->MenuWithIcon(StrL("Github"), IconName::Github, NmGithub)
        ->MenuWithIcon(StrL("Inbox"), IconName::Inbox, NmInbox)
        ->MenuWithIcon(StrL("Search (SVG bytes)"),
                       component::Icon::Empty(cx)->Data(Str(kSearchSvg)),
                       NmSearch)
        ->Separator()
        ->MenuWithDisabled(StrL("Disabled item"), true, NmDisabled)
        ->MenuWithCheck(StrL("Word Wrap"), self->wordWrap, NmWordWrap)
        ->Separator()
```

**源码**：`src/ui/native_menu.h`

<a id="pagination"></a>

### `pagination`

分页器：当前页、总页数、可见页数、紧凑模式与跳页回调。

**构造**

```cpp
Pagination* Pagination::New(Ctx* cx, int64_t page, int64_t total)
```

**属性函数（8 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Id` | `Str s` | — |
| `CurrentPage` | `int64_t page` | current_page: at least 1. |
| `TotalPages` | `int64_t pages` | total_pages: at least 1, and the current page no further than it. |
| `VisiblePages` | `int64_t n` | — |
| `Compact` | `bool v = true` | — |
| `Disabled` | `bool v` | — |
| `WithSize` | `UiSize s` | — |
| `OnChange` | `Listener fn` | — |

**用法**（摘自 `examples/story/pagination.cpp`）

```cpp
    StorySectionAdd(def, component::Pagination::New(cx, self->page, 10)
                             ->Id(StrL("basic-pagination"))
                             ->WithSize(self->toolbar.size)
                             ->OnChange(Listen(cx, &SetPage))
                             ->IntoEl());
    page->Child(def);

    El* many = StorySection(
        cx, "Visible Pages",
        "Control how many page links remain visible in a larger result set.");
    StorySectionAdd(many, component::Pagination::New(cx, self->pageMany, 50)
                              ->Id(StrL("many-pages-pagination"))
                              ->VisiblePages(10)
                              ->WithSize(self->toolbar.size)
                              ->OnChange(Listen(cx, &SetPageMany))
                              ->IntoEl());
    page->Child(many);

    El* compact = StorySection(cx, "Compact Style", nullptr);
    StorySectionAdd(compact,
                    component::Pagination::New(cx, self->pageCompact, 10)
                        ->Id(StrL("compact-pagination"))
```

**源码**：`src/ui/pagination.h`

<a id="command"></a>

### `command`

命令面板（Cmd+K 式）：搜索框 + 分组命令 + 快捷键提示，`CommandState` 保存查询、选中项和分组，支持自定义头部/底部。

Rust 原版说明：A command palette: a search field over a filtered list of commands, with groups, Action keybinding hints and keyboard navigation.  [`Command`] owns the entries and rendering policy; [`CommandState`] holds interaction state such as the query, focus, selection, and scrolling.

**构造**

```cpp
Command* Command::New(Ctx* cx, Str id, Entity<CommandState> state)
```

**属性函数（19 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Entries` | `const CommandEntry* entries, int n` | — |
| `Items` | `const CommandItem* items, int n` | The ungrouped form: the items occupy section 0 and keep the position they were given, which is what Rust's `.items(..)` comes to. |
| `Searchable` | `bool v` | — |
| `Filterable` | `bool v` | Keep the field, the spinner and the keys, and leave the filtering to whoever answers `OnQuery`. A query change then hands the highlight back to the first item r |
| `HighlightMatches` | `bool v = true` | — |
| `Placeholder` | `Str s` | — |
| `Empty` | `El* e` | — |
| `Header` | `El* e` | — |
| `Header` | `El* (*build)(Ctx* cx, const CommandState* s)` | — |
| `Footer` | `El* e` | — |
| `MaxH` | `float v` | — |
| `Bordered` | `bool v` | — |
| `ScrollBounce` | `bool v` | — |
| `W` | `float v` | — |
| `Refine` | `const Style& s, uint32_t fields` | — |
| `OnQuery` | `Listener fn` | — |
| `OnSelect` | `Listener fn` | — |
| `OnConfirm` | `Listener fn` | — |
| `OnCancel` | `Listener fn` | — |

**枚举/外观**

- `CommandEntryKind`：Item / Group / Separator
- `CommandRowKind`：Heading / Item / Separator
- `CommandEventKind`：Query / Select / Confirm / Cancel

**用法**（摘自 `examples/story/command.cpp`）

```cpp
            component::Command::New(cx, StrL("command-dialog"), story->dialog)
                ->Entries(gSuggestionEntries, 3)
                ->Bordered(false)
                ->Refine(Style{.radius = ThemeNow(cx->app).radiusLg},
                         StyleFieldRadius)
                ->Placeholder(StrL("Type a command or search..."))
                ->OnConfirm(Listen(cx, &CommandMenuDialog::OnConfirm))
                ->Header(MatchesHeader)
                ->Footer(KeyHintsFooter(cx))
                ->IntoEl();
        return PaletteDialog(cx, palette,
                             Listen(cx, &CommandMenuDialog::OnClose));
    }
};

static void OpenCommandDialog(CommandStory*, Ctx* cx, const ClickEvent*) {
    Entity<CommandMenuDialog> dialog = EntityNew<CommandMenuDialog>(cx->app);
    dialog.Get(cx)->owner = Entity<CommandStory>{cx->self};
    WindowOpenDialog(cx, dialog);
}

static El* StockEmpty(Ctx* cx) {
```

**源码**：`src/ui/command.h`

<a id="notification"></a>

### `notification`

应用内通知（Toast 堆栈）：`NotificationList` 管容器，通知项可带标题、描述、图标与操作，自动消失或手动关闭。

**构造**

```cpp
NotificationList* New(Ctx* cx, Entity<NotificationListState> state)
```

**属性函数（1 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `NotificationSystemFind` | `int id, Window* win` | — |

**用法**（摘自 `examples/story/notification.cpp`）

```cpp
    component::Notification item = component::Notification::New();
    item.id = spec.id;
    item.Message(Str(spec.message)).Autohide(spec.timeoutMs != 0);
    if (spec.hasType) {
        item.WithType(spec.type);
    }
    if (spec.title) {
        item.Title(Str(spec.title));
    }
    if (which == 9) item.Id<UniqueNotice>();
    if (which == 10) item.Id1<KeyedNotice>(1);
    if (which == 11) item.Id1<KeyedNotice>(2);
    if (which == 20) {
        item.Id<ActionNotice>()
            .Title(StrL("Uh oh! Something went wrong."))
            .Message(StrL("There was a problem with your request."))
            .Action(EntityNew<RetryActionView>(cx->app));
    }
    if (which == 21) {
        item.Id<ClickCloseNotice>()
            .OnClick(Listen(cx, &ClickNote))
            .OnClose(Listen(cx, &CloseNote))
```

**源码**：`src/ui/notification.h`

<a id="message_scroller"></a>

### `message_scroller`

消息列表滚动器：贴底滚动、加载更早、滚动到底部按钮、底部渐隐与自定义行渲染。

**构造**

```cpp
MessageScroller* MessageScroller::New(Ctx* cx, Str id, Entity<MessageScrollerState> state, MessageScrollerRowFn renderer, void* user)
```

**属性函数（12 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `H` | `float px` | A fixed height for the scroller, in DIPs; without one it fills. |
| `Scrollbar` | `bool value` | — |
| `JumpButton` | `bool value` | — |
| `WithJumpButtonLabel` | `Str label` | — |
| `WithContentStyle` | `const Style& s, uint32_t fields` | — |
| `WithListStyle` | `const Style& s, uint32_t fields` | — |
| `WithRowStyle` | `const Style& s, uint32_t fields` | — |
| `WithJumpButtonStyle` | `const Style& s, uint32_t fields` | — |
| `WithJumpButtonRenderer` | `MessageScrollerButtonFn fn` | — |
| `WithJumpButtonTransition` | `float ms` | How long the built-in jump button takes to enter or leave. A zero duration disables its transition; reduced motion always adopts the final state at once. |
| `WithBottomFade` | `Rgba color` | Fade the transcript's bottom edge into `color`. The fade shows only while the reader is away from the live edge — at the bottom nothing is clipped — and sits un |
| `Refine` | `const Style& s, uint32_t fields` | — |

**用法**（摘自 `examples/story/message_scroller.cpp`）

```cpp
        component::MessageScroller::New(
            cx, StrL("message-scroller-demo"), self->scroller, &MsRow,
            MsRowsOf(cx, &self->messages, self->unreadIndex))
            ->WithListStyle(listPad, StyleFieldPad)
            ->WithBottomFade(th.background)
            ->IntoEl()));
    frame->Child(Div(a)->W(kFill)->PadX(20)->PadB(20)->Child(
        Div(a)
            ->FlexCol()
            ->W(kFill)
            ->Gap(4)
            ->Pad(8)
            ->Radius(th.radius * 2.f)
            ->Bg(th.tokens.muted)
            ->Child(component::Input::New(cx,
                                          StrL("message-scroller-"
                                               "composer"),
                                          &self->composer)
                        ->Appearance(false)
                        ->IntoEl())
            ->Child(Div(a)->FlexRow()->W(kFill)->JustifyEnd()->Child(
                component::Button::New(cx, StrL("message-scroller-send"))
```

**源码**：`src/ui/message_scroller.h`

## 数据展示

<a id="table"></a>

### `table`

表格：`Columns` 定义列（标题、宽度、对齐），`Rows`/`Delegate` 提供数据，支持条带、边框、固定列、滚动条、选中与虚拟化。

**构造**

```cpp
Table* Table::New(Ctx* cx, Str id)
DataTable* New(Ctx* cx, Str id, Entity<TableState> state)
TableCellEl* New(Ctx* cx)
```

**属性函数（38 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Columns` | `const TableColumn* cols, int n` | — |
| `Delegate` | `const TableDelegate& value` | — |
| `Stripe` | `bool v` | — |
| `Bordered` | `bool v` | — |
| `FocusRing` | `bool v` | FocusableExt::focus_ring. False skips the keyboard focus outline. |
| `AccessibilityLabel` | `Str s` | data_table.rs accessibility_label. |
| `FixedColsBorder` | `bool v` | — |
| `ScrollbarVisible` | `bool vertical, bool horizontal` | — |
| `ScrollbarMode` | `gpui::ScrollbarMode mode` | Override the theme's mode for both visible scrollbars. |
| `ScrollBounce` | `bool v` | Bounce the rows at the vertical boundaries. Headers and scrollbars stay fixed. On by default on iOS, Android and macOS, off elsewhere. |
| `WithSize` | `UiSize s` | — |
| `RowHeight` | `float px` | Size::Size(px), which the story's 48px row offers. |
| `HeaderRowHeight` | `float px` | header_row_height: each header row, including column-group rows. Body rows keep RowHeight. |
| `GroupHeader` | `const TableGroupCell* cells, int n` | — |
| `H` | `float px` | — |
| `Empty` | `El* e` | — |
| `ContextMenu` | `PopupMenu* (*fn)(Ctx*, void*, int, PopupMenu*)` | — |
| `LastEmptyCol` | `El* (*fn)(Ctx*, void*)` | — |
| `OnVisibleRows` | `void (*fn)(Ctx*, void*, int, int)` | — |
| `OnVisibleCols` | `void (*fn)(Ctx*, void*, int, int)` | — |
| `CellText` | `Str (*fn)(Ctx*, void*, int, int)` | — |
| `CellLabel` | `Str (*fn)(Ctx*, void*, int, int)` | — |
| `RowLabel` | `Str (*fn)(Ctx*, void*, int)` | — |
| `FitColumn` | `bool (*fn)(Ctx*, void*, int, float*)` | TableDelegate::fit_column, for a table that is not driven by the whole delegate table. The same hook as TableDelegate::fitColumn. |
| `BuildEl` | `—` | The table itself, before the context menu is hung off it. |
| `ColSpan` | `int n` | — |
| `TextCenter` | `—` | — |
| `TextRight` | `—` | — |
| `W` | `float v` | — |
| `Child` | `El* e` | — |
| `Id` | `Str name` | Give the row and its children a stable element path across reordering. By default the table identifies the row by its position in the group. |
| `Bg` | `Background c` | — |
| `Hover` | `const StateStyle& style` | — |
| `Child` | `TableCellEl* c` | — |
| `Child` | `TableRow* r` | — |
| `Bordered` | `bool v = true` | `.border_1().border_color(..).rounded(..)`, which the story's second table asks for by hand. Kept as one flag rather than as a style refinement, since a frame i |
| `Child` | `TableGroup* g` | — |
| `Child` | `TableCaption* c` | — |

**枚举/外观**

- `ColumnFixed`：Left / Right
- `TableAlign`：Left / Center / Right
- `TableGroupKind`：Header / Body / Footer

**用法**（摘自 `examples/story/table.cpp`）

```cpp
    component::Table* table = component::Table::New(cx, StrL("invoices"))
                                  ->WithSize(size);
    table->Child(component::TableHeader::New(cx)->Child(
        component::TableRow::New(cx)
            ->Child(TextHead(cx, StrL("Invoice"))->W(150))
            ->Child(TextHead(cx, StrL("Status"))->ColSpan(2))
            ->Child(TextHead(cx, StrL("Amount"))->TextRight())
            ->Child(TextHead(cx, StrL("Date"))->TextRight())));
    component::TableGroup* body = component::TableBody::New(cx);
    StateStyle hover;
    hover.Bg(th.tokens.tableHover);
    for (int i = 0; i < nInvoices; i++) {
        const Invoice& inv = kInvoices[i];
        // The method cell is one string with a newline in it upstream, which
        // is two runs in a column here.
        component::TableCellEl* method = component::TableCell::New(cx);
        El* methodCol = Div(a)->FlexCol();
        methodCol->Child(StoryTxt(cx, Str(inv.method), 14, th.foreground));
        if (inv.method2) {
            methodCol->Child(StoryTxt(cx, Str(inv.method2), 14, th.foreground));
        }
        method->Child(methodCol);
```

**源码**：`src/ui/table.h`

<a id="data_table"></a>

### `data_table`

表格的**数据模型**层：列定义、单元格渲染、排序与行选择，渲染由 `table` 组件消费。

**构造**

```cpp
（本组件没有自己的 New，通过子类型或静态函数构造，见属性表）
```

**用法**（摘自 `examples/story/data_table.cpp`）

```cpp
        component::DataTable::New(cx, StrL("data-table"), self->table)
            ->Columns(cols, nColumns)
            ->Rows(kRowCounts[self->rowCount], self, DtCellFor)
            ->RowHeight(kSizeRowH[self->size])
            ->Stripe(self->options[DtOptStriped])
            ->ContextMenu(DtContextMenu)
            ->OnVisibleRows(DtVisibleRows)
            ->OnVisibleCols(DtVisibleCols)
            ->CellText(DtCellText)
            ->CellLabel(DtCellText)
            ->FitColumn(DtFitColumn);
    if (kHeaderRowH[self->headerRowH] > 0) {
        table->HeaderRowHeight(kHeaderRowH[self->headerRowH]);
    }
    if (self->options[DtOptGroupHeaders]) {
        table->GroupHeader(kGroup1, 7)->GroupHeader(kGroup2, 13);
    }
    if (self->wantExport) {
        self->wantExport = false;
        Vec<Str> heads, cells;
        table->Dump(&heads, &cells);
        StrBuilder sb;
```

**源码**：`src/ui/data_table.h`

<a id="list"></a>

### `list`

列表容器：`Sections` 分组、`Count` 每组的行数，行内容由 delegate 提供；支持选中、次级选中、确认态、空态与加载态。

**构造**

```cpp
List* List::New(Ctx* cx, Str id, Entity<ListState> state)
ListItem* New(Ctx* cx, El* child)
```

**属性函数（22 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `ListLoadingView` | `Ctx* cx, float h = 0` | One row. Rust's ListItem is what a delegate's render_item hands back: the content is the caller's and the selected / confirmed styling is the list's. list/loadi |
| `Selected` | `bool v` | — |
| `SecondarySelected` | `bool v` | — |
| `Confirmed` | `bool v` | — |
| `CheckIcon` | `IconName icon` | — |
| `Disabled` | `bool v` | — |
| `Style` | `const StateStyle& s` | — |
| `AccessibilityLabel` | `Str label` | — |
| `ListSeparatorItem` | `Ctx* cx, El* child = nullptr` | list/separator_item.rs: a row that is a rule rather than an item. It is a disabled ListItem in Rust, so it is never selected and never answers a click; the call |
| `WithDelegate` | `const ListDelegate& value` | — |
| `Sections` | `const int* counts, int n` | The sections and their item counts, which the state flattens. |
| `Count` | `int n` | — |
| `Searchable` | `InputState* search, Listener onFocus` | — |
| `SearchPlaceholder` | `Str value` | — |
| `WithSize` | `UiSize value` | — |
| `ScrollbarVisible` | `bool value` | — |
| `ScrollBounce` | `bool value` | — |
| `Padding` | `float value` | — |
| `Loading` | `El* e` | — |
| `Initial` | `El* e` | — |
| `Empty` | `El* e` | — |
| `H` | `float px` | — |

**用法**（摘自 `examples/story/list.cpp`）

```cpp
        component::List::New(cx, StrL("list-story"), self->list)
            ->Padding(8)
            ->Headers(&SectionHeader, &SectionFooter)
            ->Items(self, &RenderQuote);
    int counts[8];
    for (int i = 0; i < kSectionCount; i++) {
        counts[i] = kSections[i].count;
    }
    list->Sections(counts, kSectionCount);
    if (self->searchable) {
        list->Searchable(&self->search, Listen(cx, &FocusSearch));
    }
    El* frame = list->IntoEl()
                    ->Flex1()
                    ->W(kFill)
                    ->Border(1, ThemeNow(cx->app).border)
                    ->Radius(ThemeNow(cx->app).radius);
    page->Child(frame);
    return page;
}

STORY_PAGE(StoryList, ListStory);
```

**源码**：`src/ui/list.h`

<a id="virtual_list"></a>

### `virtual_list`

虚拟滚动列表：只构建可见行，`UniformList` 用于固定行高（按索引算偏移），可变行高用 `List`（累计高度 + 二分）。

**构造**

```cpp
VirtualList* VirtualList::New(Ctx* cx, int count)
```

**属性函数（13 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Id` | `Str v` | — |
| `RowH` | `float v` | — |
| `ViewH` | `float v` | — |
| `ScrollY` | `float v` | — |
| `ScrollX` | `float v` | — |
| `Sizes` | `const float* v` | — |
| `MeasureRows` | `uint8_t* flags` | — |
| `Handle` | `VirtualListScrollHandle* h` | — |
| `Scroll` | `int id, Listener onScroll` | — |
| `Axis` | `ScrollAxis v` | — |
| `Pad` | `float v` | — |
| `Row` | `El* (*fn)(Ctx*, int)` | The row builder. Rust's is a closure that captured `cx`, so this takes one: a row that reads the theme has no other way to. |
| `Row` | `VirtualRowFn fn, void* user` | — |

**用法**（摘自 `examples/story/virtual_list.cpp`）

```cpp
    El* list = component::VirtualList::New(cx, rows)
                   ->Id(StrL("virtual-list-story"))
                   ->RowH(kRowH)
                   ->Handle(&self->handle)
                   ->ScrollX(self->scrollX)
                   ->Axis(kVlAxisOf[self->axis])
                   ->Scroll(1, Listen(cx, &VirtualListStory::OnScroll))
                   ->Row(VlRow, (void*)(intptr_t)self->columns)
                   ->IntoEl();
    self->visible = VirtualListHandleRange(&self->handle, nullptr, rows, kRowH);
    // The range the list reports, read after it was built rather than before:
    // a page rendered once — which is what a screenshot catches — would
    // otherwise show the 0..0 it started at.
    page->Child(StoryTxt(
        cx,
        StoryFmt(cx, "Visible: %d..%d", self->visible.first, self->visible.end),
        16, th.foreground));
    // div().w_full().flex_1().min_h_64(): the list fills the rest of the
    // pane and is virtualized against the box it was laid out in.
    page->Child(Div(a)
                    ->FlexCol()
                    ->W(kFill)
```

**源码**：`src/ui/virtual_list.h`

<a id="searchable_list"></a>

### `searchable_list`

带搜索的列表：输入即过滤、上下键移动选中、回车确认；`SearchableListState` 保存查询与选中项。

**构造**

```cpp
SearchableList* SearchableList::New(Ctx* cx, Str id, Entity<SearchableListState> st, InputState* query)
SearchableGroup* New(Str title)
SearchableVec* New(const SearchableListItem* items, int nItems)
```

**属性函数（17 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Item` | `const SearchableListItem& item` | — |
| `Items` | `const SearchableListItem* items, int nItems` | — |
| `Push` | `const SearchableListItem& item` | — |
| `Checked` | `bool value` | — |
| `CheckIcon` | `IconName value` | — |
| `Disabled` | `bool value` | — |
| `Selected` | `bool value` | — |
| `WithSize` | `UiSize value` | — |
| `Child` | `El* child` | — |
| `Refine` | `const Style& value, uint32_t fields` | — |
| `SearchableListPlaceMenu` | `Ctx* cx, El* menu, SearchableListState* state` | — |
| `OnQueryFocus` | `Listener fn` | — |
| `Empty` | `El* e` | — |
| `W` | `float v` | — |
| `MaxH` | `float v` | — |
| `InSelect` | `bool v` | — |
| `ScrollBounce` | `bool v` | Bounce the option list at its vertical boundaries. On by default on iOS, Android and macOS, off elsewhere. |

**枚举/外观**

- `SearchableListMode`：Single / Multi
- `SearchableListChangeKind`：Select / Deselect

**源码**：`src/ui/searchable_list.h`

<a id="tree"></a>

### `tree`

树形控件：`Tree` 容器 + `TreeItem` 项，支持展开/折叠、选中、多选与异步加载子节点，行高与缩进可调。

**构造**

```cpp
Tree* Tree::New(Ctx* cx, Str id, Entity<TreeState> state)
```

**属性函数（4 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `H` | `float v` | — |
| `Icons` | `bool v` | — |
| `ScrollBounce` | `bool v` | Bounce at the vertical boundaries. On by default on iOS, Android and macOS, off elsewhere. |
| `ContextMenu` | `TreeContextMenuFn fn, void* user = nullptr` | — |

**用法**（摘自 `examples/story/tree.cpp`）

```cpp
    box->Child(component::Tree::New(cx, StrL("tree"), self->tree)
                   ->H(530)
                   ->ContextMenu(&TreeContextMenu)
                   ->IntoEl());
    col->Child(box);

    El* status = Div(a)->FlexRow()->W(kFill)->Gap(12)->JustifyBetween();
    if (s && s->selected >= 0) {
        const TreeItem* it = TreeEntryItem(s, s->selected);
        status->Child(StoryTxt(cx,
                               StoryFmt(cx, "Selected Index: %d", s->selected),
                               16, th.foreground));
        if (it) {
            status->Child(component::Label::New(cx, StrL("Selected:"))
                              ->Secondary(it->label)
                              ->IntoEl());
        }
    }
    col->Child(status);
    if (self->message.s) {
        col->Child(StoryTxt(cx, self->message, 14, th.mutedFg));
    }
```

**源码**：`src/ui/tree.h`

<a id="description_list"></a>

### `description_list`

键值对详情列表（左标签、右值），可横向、纵向、多列布局，支持分隔线与自定义标签宽度。

**构造**

```cpp
DescriptionList* DescriptionList::New(Ctx* cx)
```

**属性函数（12 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Horizontal` | `Ctx* cx` | — |
| `Vertical` | `Ctx* cx` | — |
| `Item` | `Str label, Str value, int span = 1` | The value is text; Value() takes a built element instead. |
| `ItemEl` | `Str label, El* value, int span = 1` | — |
| `Child` | `const DescriptionItem& item` | — |
| `Separator` | `—` | — |
| `Columns` | `int n` | — |
| `LabelWidth` | `float w` | — |
| `Bordered` | `bool v` | — |
| `Layout` | `Axis axis` | — |
| `Vertical` | `bool v = true` | — |
| `WithSize` | `UiSize s` | — |

**枚举/外观**

- `DescriptionTextKind`：String / Text / AnyElement

**用法**（摘自 `examples/story/description_list.cpp`）

```cpp
        component::DescriptionList::New(cx)
            ->Columns(3)
            ->Vertical(self->vertical)
            ->Bordered(self->bordered)
            ->WithSize(self->toolbar.size)
            ->ItemEl(StrL("Name"), Md(cx, StrL("GPUI Component")))
            ->ItemEl(
                StrL("Description"),
                Md(cx, StrL("UI components for building fantastic desktop "
                            "application by using GPUI.\n\n"
                            "Contains a lot of useful UI components, such as "
                            "**Button**, **Input**, **Table**, **List**, "
                            "**Select**, **DatePicker** ...\n\n"
                            "You can easily create your native desktop "
                            "application by using GPUI Component.")),
                3)
            ->ItemEl(StrL("Version"), Md(cx, StrL("0.1.0")))
            ->ItemEl(StrL("License"), Md(cx, StrL("Apache-2.0")))
            ->ItemEl(StrL("Author"), Md(cx, StrL("Longbridge")))
            ->Separator()
            ->ItemEl(StrL("Repository"),
                     Md(cx, StrL("https://github.com/longbridge/"
```

**源码**：`src/ui/description_list.h`

<a id="questionnaire"></a>

### `questionnaire`

问卷/多步表单：`QuestionnaireState` 保存当前题与答案，每题可选、可跳过，带进度指示与快捷键。

Rust 原版说明：Composable questionnaire controls.  The behavior — answers, validation, navigation, focus and shortcuts — lives in [`gpui_base::questionnaire`]; this module is its skin. The public path stays `gpui_component::questionnaire::*` for both halves.

**构造**

```cpp
Questionnaire* Questionnaire::New(Ctx* cx, Entity<QuestionnaireState> state)
QuestionnaireProgress* New(Ctx* cx, Entity<QuestionnaireState> state)
QuestionnaireTitle* New(Ctx* cx, Entity<QuestionnaireState> state, Str item)
```

**属性函数（8 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `WithSize` | `UiSize s` | — |
| `Child` | `El* e` | — |
| `Refine` | `const Style& refinement, uint32_t fields` | — |
| `IndicatorStyle` | `const Style& value, uint32_t fields` | — |
| `ContentStyle` | `const Style& value, uint32_t fields` | — |
| `ShortcutStyle` | `const Style& value, uint32_t fields` | — |
| `RenderIndicator` | `QuestionnaireChoiceRenderer fn` | — |
| `RenderShortcut` | `QuestionnaireChoiceRenderer fn` | — |

**源码**：`src/ui/questionnaire.h`

<a id="chart"></a>

### `chart`

图表。`ChartSeries` 是数据（一组 y 值 + 颜色 + 标签），各类图表都从这里构造：`AreaChart`/`LineChart`/`BarChart`/`CandlestickChart`/`RadarChart`/`PieChart`/`SankeyChart`；hover 时自动显示十字线、圆点和 tooltip。

**构造**

```cpp
PieChart* New(Ctx* cx, const char* file = __builtin_FILE(), int line = __builtin_LINE())
AreaChart* New(Ctx* cx, const float* ys, int n, const char* file = __builtin_FILE(), int line = __builtin_LINE())
AreaChart* New(Ctx* cx, const double* ys, int n, const char* file = __builtin_FILE(), int line = __builtin_LINE())
```

**属性函数（67 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `ChartOf` | `El* e` | The series a chart element carries, and null for any other element. |
| `ChartOf` | `const El* e` | — |
| `Slice` | `float value, Rgba color, float outerInset = 0` | — |
| `Label` | `Str text` | — |
| `OuterRadius` | `float r` | — |
| `InnerRadius` | `float r` | — |
| `InnerRadiusRatio` | `float ratio` | A fraction of the ring's outer radius, from 0 (a pie) to 1. NaN is no hole. Replaces InnerRadius; the last call applies. |
| `PadAngle` | `float radians` | — |
| `LabelGap` | `float gap` | — |
| `LabelColor` | `Rgba c` | — |
| `TooltipName` | `Str name` | tooltip_name(..): the slice just added names itself in the hover row, without `Label` drawing leader lines around the ring. |
| `TooltipValue` | `Str value` | tooltip_value(..): the row's value text for the slice just added — for a value that is already a ratio, or one drawn from an adjusted number that should not be  |
| `Y` | `const float* ys` | `.y(..)`: another series over the same axes. The `Stroke`, `Fill` and `Tooltip` after it belong to that series, the way Rust's chain does. |
| `Tooltip` | `Str name` | name(..): what the tooltip calls the series. |
| `Stroke` | `Rgba c` | — |
| `Fill` | `Rgba c` | — |
| `Fill` | `Rgba top, Rgba bottom` | fill(linear_gradient(0., stop(bottom, 0.), stop(top, 1.))). |
| `Overlay` | `bool v = true` | — |
| `Dot` | `bool v = true` | — |
| `ValueAxis` | `bool on = true` | Show or hide the value-axis tick labels. Enabling this reserves 32 DIPs along the band axis (left of vertical bars, below horizontal ones) for them. Default fal |
| `ValueTickCount` | `int count` | How many ticks the value axis carries, evenly spaced from the baseline to the far edge with both ends included, which drives both the grid lines and the value-a |
| `ValueAxisLabelPlacement` | `AxisLabelPlacement placement` | value_axis_label_placement: in a gutter beside the bars (Outside, the default), or inside the plot beside their grid lines, which keeps the bars' room. |
| `ValueTickFormat` | `ChartTickFormatFn format, void* user = nullptr` | value_tick_format: the text of each value-axis tick label from its value. Default is whole numbers bare and the rest to one decimal. |
| `BandCount` | `int count` | band_count: lay the band axis out for `count` bands instead of the data's own length; the data takes the leading ones, so each bar keeps its width and place as  |
| `BandTickCount` | `int count` | band_tick_count: label `count` of the bands, spread evenly from the first to the last, instead of every TickMargin-th. |
| `GridDashed` | `bool dashed` | grid_dashed: default true. |
| `LabelAxis` | `bool v` | label_axis(false): no band axis line or band labels, and no room kept for them under the bars. |
| `Grid` | `bool v` | grid(false): no grid lines. |
| `PaddingInner` | `float v` | Set the gap between neighbouring bars, as a share of each band. Default 0.4. |
| `PaddingOuter` | `float v` | Set the gap before the first bar and after the last, as a share of a band. Default 0.2. |
| `MaxBandWidth` | `float width` | Keep every bar at most `width` wide, so a few bars across a wide chart stay narrow instead of filling their bands. Default 30. |
| `MinLength` | `float length` | Draw every bar at least `length` DIPs long, so a zero or tiny value still shows a stub instead of disappearing into the baseline. The stub grows away from the z |
| `Radius` | `float v` | — |
| `Domain` | `float lo, float hi` | — |
| `Alignment` | `BarAlign v` | — |
| `Base` | `const float* y0` | — |
| `LabelValues` | `bool v = true` | BarChart::label(|d| d.desktop.to_string()). |
| `LabelColors` | `const Rgba* colors` | label_color(|d| ..): one colour per bar's label, instead of the theme's foreground for all of them. The array is the caller's and has to outlive the frame. |
| `Fills` | `const Rgba* colors` | — |
| `FillGradient` | `Rgba from, Rgba to, bool perBar = false` | fill_gradient: `perBar` runs the whole ramp inside every bar rather than across the chart's range. |
| `FillGradientDiagonal` | `Rgba from, Rgba to` | fill(|_, bar, chart, _|): one ramp across the whole plot's diagonal, each bar showing the slice of it under its own footprint. |
| `Colors` | `Rgba up, Rgba down` | — |
| `Padding` | `float v` | — |
| `BodyWidthRatio` | `float v` | — |
| `Value` | `const float* ys` | value(..): another series over the same spokes. |
| `Labels` | `const char* const* l` | — |
| `Labels` | `const RadarLabel* l` | — |
| `LabelGap` | `float v` | — |
| `MaxValue` | `float v` | max_value(..): the value at the outer ring, which is 0..v. |
| `OuterRadius` | `float v` | — |
| `GridLevels` | `int v` | — |
| `Node` | `Str label` | A node, by the order they are added — a link names them by index. |
| `NodeColored` | `Str label, Rgba color` | — |
| `NodeValue` | `Str text` | The value and the note of the node just added. |
| `NodeNote` | `Str text, Rgba color` | — |
| `CustomLabel` | `SankeyLabel label` | — |
| `CustomLabels` | `const SankeyLabel* labels, int n` | — |
| `Link` | `int source, int target, double value` | — |
| `NodeWidth` | `float v` | — |
| `NodePadding` | `float v` | — |
| `NodeAlign` | `SankeyAlign v` | — |
| `Iterations` | `int v` | — |
| `ValueScale` | `SankeyValueScale v` | — |
| `NodeCornerRadius` | `float v` | — |
| `LinkOpacity` | `float v` | — |
| `MinLinkWidth` | `float v` | — |
| `ShowValues` | `bool v = true` | — |

**枚举/外观**

- `ChartKind`：Area / Line / Bar / Candlestick / Radar
- `BarAlign`：Bottom / Top / Left / Right
- `Kind`：Text / Element

**源码**：`src/ui/chart.h`

<a id="diff"></a>

### `diff`

文本 diff 视图。`DiffState` 保存左右两侧内容与折叠状态；支持行级与字级（inline）差异、行号、gutter 标记、上下文行数和可折叠片段。

Rust 原版说明：Readonly, virtualized patch display inspired by Diffs from Pierre. Parse an externally supplied patch into [`DiffFile`]s, retain one [`DiffState`] for all of them in the owner, and build [`Diff`] during rendering.

**构造**

```cpp
Diff* Diff::New(Ctx* cx, Entity<DiffState> state)
```

**属性函数（30 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Unchanged` | `Str path, Str text` | A file shown in full, for reference, without changes. It appears as a single column in every display mode. |
| `Excerpts` | `Str path, const DiffExcerpt* parts, int count` | Parts of a file shown for reference, without changes, each keeping its own line numbers, in file order without overlap. Zero is clamped to 1. Like Unchanged it  |
| `ParseConflicts` | `Str path, Str text, DiffParseError* error` | — |
| `WithLanguage` | `Str language` | — |
| `WithMode` | `DiffMode mode` | — |
| `WithContextLines` | `bool has, int lines` | — |
| `WithExpansionLines` | `int lines` | — |
| `WithMinCollapsedLines` | `int lines` | — |
| `WithInlineUnit` | `bool on, DiffInlineUnit unit` | — |
| `WithInlineMaxLineLength` | `int length` | — |
| `WithSyntaxMaxLineLength` | `int length` | — |
| `WithSyntaxHighlighter` | `DiffSyntaxHighlighter fn, void* data` | HighlightStyle over one byte range of a hunk side. `weight` 0 and `hasColor` false leave those fields unset. A range that splits a UTF-8 sequence is dropped. |
| `LineNumber` | `bool v` | — |
| `SyntaxHighlight` | `bool v` | — |
| `HeaderVisible` | `bool v` | — |
| `HoverHighlight` | `DiffHoverHighlight v` | — |
| `HunkSeparator` | `DiffHunkSeparator v` | — |
| `ChangeIndicator` | `DiffChangeIndicator v` | — |
| `ChangeBackground` | `bool v` | — |
| `SoftWrap` | `bool v` | — |
| `SplitRatio` | `float ratio` | Share of the viewport used by the original column in split mode. |
| `Annotations` | `const DiffAnnotation* items, int count` | — |
| `Decorations` | `const DiffDecoration* items, int count` | — |
| `SpanHighlights` | `const DiffSpanHighlight* items, int count` | — |
| `GutterMarkers` | `const DiffGutterMarker* items, int count` | — |
| `RenderHeader` | `El* (*fn)(Ctx*, const DiffFile*, void*), void* user` | — |
| `Header` | `El* (*fn)(Ctx*, const DiffFile*, void*), void* user` | — |
| `HeaderPrefix` | `El* (*fn)(Ctx*, const DiffFile*, void*), void* user` | — |
| `HeaderSuffix` | `El* (*fn)(Ctx*, const DiffFile*, void*), void* user` | — |
| `TextCursor` | `CursorKind cursor` | The pointer shown over source text, such as a pointing hand while the hovered span is a link. |

**枚举/外观**

- `DiffSide`：Original / Modified
- `DiffMode`：Split / Unified
- `DiffFileStatus`：Added / Deleted / Modified / Renamed / Copied / Unchanged / Conflicted
- `DiffInlineUnit`：Word / Character

**用法**（摘自 `examples/story/diff.cpp`）

```cpp
        component::Diff::New(cx, self->state)
            ->HunkSeparator(sep)
            ->ChangeIndicator(mark)
            ->ChangeBackground(self->background)
            ->HoverHighlight(self->hover ? component::DiffHoverHighlight::Both
                                         : component::DiffHoverHighlight::None)
            ->SoftWrap(self->wrap);
    if (self->example == 0) {
        if (!self->diagnosticReady) {
            component::DiffLinePosition at = component::DiffLinePosition::New(
                StrL("src/retry.rs"), component::DiffSide::Modified, 21);
            self->diagnostic =
                component::DiffDecoration::New(component::DiffLineRange::New(
                    StrL("src/retry.rs"), component::DiffSide::Modified, 21,
                    21));
            self->overflow =
                component::DiffGutterMarker::New(StrL("overflow"), at)
                    .WithLabel(StrL("Possible overflow"));
            self->diagnosticReady = true;
        }
        using component::DiffAnnotation;
        int count = len(self->comments);
```

**源码**：`src/ui/diff.h`

<a id="attachment"></a>

### `attachment`

附件卡片，常放在输入框下方或消息里。`Attachment` 是整体，`AttachmentMedia` 是左侧缩略图，`AttachmentContent` 里放 `AttachmentTitle` / `AttachmentDescription`，`AttachmentStatus` 显示上传进度。

**构造**

```cpp
AttachmentMedia* New(Ctx* cx)
AttachmentTitle* New(Ctx* cx, Str text)
AttachmentDescription* New(Ctx* cx, Str text)
```

**属性函数（24 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Src` | `Str source` | — |
| `Overlay` | `El* overlay` | Centered content above the preview and above the status treatment. |
| `Child` | `El* e` | — |
| `WithSize` | `UiSize value` | — |
| `Refine` | `const Style& s, uint32_t fields` | — |
| `Layout` | `const AttachmentSlotLayout& layout` | Fills the slot in from the attachment that owns it. |
| `Status` | `AttachmentStatus value` | — |
| `WithShimmerStyle` | `const ShimmerStyle& value` | — |
| `Title` | `AttachmentTitle* value` | — |
| `Description` | `AttachmentDescription* value` | — |
| `LayoutForAxis` | `Axis axis` | — |
| `OnClick` | `Listener handler` | A stable identity for the built-in controls: the whole-card click layer, the remove control and the retry control. Make the whole card clickable. The click laye |
| `OnRemove` | `Listener handler` | A remove control riding the card's upper trailing corner: on hover on desktop, always on touch. Takes effect only together with Id. |
| `OnRetry` | `Listener handler` | A retry control while Failed: a round button over an image preview, or a link after the typed description. Only together with Id. |
| `Progress` | `float percent` | Upload progress in percent. While Uploading the media shows a progress ring instead of the spinner, a horizontal card a thin bar along its bottom edge, and a ty |
| `Tooltip` | `Str text` | A tooltip while the card is hovered, e.g. why an upload failed. Only together with Id. |
| `WithAxis` | `Axis value` | — |
| `Media` | `AttachmentMedia* value` | — |
| `Content` | `AttachmentContent* value` | — |
| `Actions` | `AttachmentActions* value` | — |
| `TrackScroll` | `float value, Listener onScroll` | track_scroll: scroll the row through the caller's offset, which `onScroll` reports back. |
| `ScrollX` | `float value` | — |
| `OnScroll` | `Listener fn` | — |
| `WithEdgeFade` | `Rgba color` | with_edge_fade: fade an edge into `color` — the surface behind the row — while attachments continue past it. |

**枚举/外观**

- `AttachmentStatus`：Pending / Uploading / Processing / Failed / Complete

**用法**（摘自 `examples/story/attachment.cpp`）

```cpp
    return component::Attachment::New(cx)
        ->Id(Str(id))
        ->WithAxis(Axis::Vertical)
        ->Status(status)
        ->OnRemove(Listen(cx, &AttachmentStory::OnRemove))
        ->Media(component::AttachmentMedia::New(cx)
                    ->Src(AttachmentPreviewSrc()));
}

// file_chip: a file attachment with a title, a description and a remove
// control.
static component::Attachment* FileChip(Ctx* cx, const char* id,
                                       component::AttachmentStatus status,
                                       const char* name,
                                       const char* description) {
    return component::Attachment::New(cx)
        ->Id(Str(id))
        ->Status(status)
        ->OnRemove(Listen(cx, &AttachmentStory::OnRemove))
        ->Media(FileMedia(cx))
        ->Content(TitleAndDescription(cx, name, description));
}
```

**源码**：`src/ui/attachment.h`

<a id="bubble"></a>

### `bubble`

对话气泡。按 `Side` 决定左右、按 `Alignment` 决定对齐，可带尾部圆角、操作按钮和表情反应（`Reactions`）。

**构造**

```cpp
Bubble* Bubble::New(Ctx* cx)
```

**属性函数（8 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Side` | `BubbleReactionSide value` | — |
| `Alignment` | `MessageAlignment value` | — |
| `Action` | `Button* action` | A typed action gives up the region's decorative content padding and takes the theme's full radius, so it reads as part of one surface. |
| `Child` | `El* e` | — |
| `WithVariant` | `BubbleVariant value` | — |
| `Content` | `BubbleContent* value` | Replace the visible content surface. Children already added directly to the bubble move into the new surface, in front of its own children, so Child composes th |
| `Reactions` | `BubbleReactions* value` | — |
| `Refine` | `const Style& s, uint32_t fields` | — |

**枚举/外观**

- `BubbleVariant`：Filled / Secondary / Muted / Tinted / Outline / Ghost / Destructive
- `BubbleReactionSide`：Top / Bottom

**用法**（摘自 `examples/story/bubble.cpp`）

```cpp
    return component::Bubble::New(cx)
        ->Alignment(component::MessageAlignment::Start);
}

static El* BubbleText(Ctx* cx, const char* text) {
    return TextEl(cx->a, Str(text))->Wrap();
}

El* BubbleStory::Render(BubbleStory* self, Ctx* cx) {
    Arena* a = cx->a;
    const Theme& th = ThemeNow(cx->app);
    El* page = Div(a)->FlexCol()->W(kFill)->Gap(16);

    El* variants = BubbleSection(
        cx, "Variants",
        "Semantic variants match the Base UI bubble treatments.", 16);
    StorySectionAdd(variants,
                    StartBubble(cx)
                        ->Child(BubbleText(cx, "A strong primary bubble."))
                        ->IntoEl());
    StorySectionAdd(variants,
                    StartBubble(cx)
```

**源码**：`src/ui/bubble.h`

<a id="message"></a>

### `message`

消息条目：角色（用户/助手/系统）、头像、头部/内容/底部，配合 `bubble` 使用；`MessageGroup` 把多条按角色归组。

**构造**

```cpp
（本组件没有自己的 New，通过子类型或静态函数构造，见属性表）
```

**属性函数（10 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `WithBubble` | `Bubble* bubble` | Add a typed bubble and inherit its ghost-surface metadata layout. Ordinary Child stays available for arbitrary elements. |
| `Aligned` | `MessageAlignment value` | — |
| `Role` | `RoleOverride value` | A stable identity, so the message can appear in the accessibility tree and keep element state across frames. The role announced for this message, e.g. ListItem  |
| `Alignment` | `MessageAlignment value` | — |
| `WithStackStyle` | `const Style& s, uint32_t fields` | — |
| `Avatar` | `El* avatarEl` | An avatar or other sender identity element, wrapped in a default slot. |
| `AvatarSlot` | `MessageAvatar* value` | — |
| `Header` | `MessageHeader* value` | — |
| `Content` | `MessageContent* value` | — |
| `Footer` | `MessageFooter* value` | — |

**枚举/外观**

- `MessageAlignment`：Start / End

**用法**（摘自 `examples/story/message.cpp`）

```cpp
        component::Message::New(cx)
            ->AvatarSlot(component::MessageAvatar::New(cx)
                             ->Child(MsgAvatar(cx, "Alice")))
            ->Header(component::MessageHeader::New(cx)
                         ->Child(TextEl(a, StrL("Alice")))
                         ->Child(TextEl(a, StrL("10:24 AM"))))
            ->Content(component::MessageContent::New(cx)->WithBubble(MsgBubble(
                cx, BubbleVariant::Secondary, "Can you review this?")))
            ->Footer(component::MessageFooter::New(cx)
                         ->Child(TextEl(a, StrL("Read"))))
            ->IntoEl());
    StorySectionAdd(
        alignment, component::Message::New(cx)
                       ->Alignment(MessageAlignment::End)
                       ->Avatar(MsgAvatar(cx, "You"))
                       ->Header(component::MessageHeader::New(cx)
                                    ->Child(TextEl(a, StrL("You")))
                                    ->Child(TextEl(a, StrL("10:25 AM"))))
                       ->Content(component::MessageContent::New(cx)->WithBubble(
                           MsgBubble(cx, BubbleVariant::Filled,
                                     "Sure — I will send notes shortly.")))
                       ->Footer(component::MessageFooter::New(cx)
```

**源码**：`src/ui/message.h`

## 窗口与导航

<a id="title_bar"></a>

### `title_bar`

窗口标题栏：标题、图标、窗口按钮；客户端装饰时由它自绘，带拖动窗口与关闭回调。

**构造**

```cpp
TitleBar* TitleBar::New(Ctx* cx)
```

**属性函数（2 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Child` | `El* e` | — |
| `OnCloseWindow` | `Listener listener` | — |

**用法**（摘自 `examples/dock.cpp`）

```cpp
    El* title = component::TitleBar::New(cx)->Child(titleRow)->IntoEl();

    El* area = component::DockArea::New(cx, StrL("main-dock"), self->dock)
                   ->IntoEl();

    component::StatusBar* bar = component::StatusBar::New(cx);
    bar->Left(self->message.s ? self->message : StrL("target/docks.json"));

    return Div(a)
        ->FlexCol()
        ->SizeFull()
        ->Bg(th.tokens.background)
        ->Child(title)
        ->Child(Div(a)->Flex1()->W(kFill)->ClipY()->Child(area))
        ->Child(bar->IntoEl());
}

int GpuiMain(int argc, char** argv) {
    (void)argc;
    (void)argv;
    App* app = AppNew();
    component::Init(app);
```

**源码**：`src/ui/title_bar.h`

<a id="status_bar"></a>

### `status_bar`

窗口底部状态栏：`Left`/`Center`/`Right` 三段，常放统计信息与版本号。

**构造**

```cpp
StatusBar* StatusBar::New(Ctx* cx)
```

**属性函数（6 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Left` | `El* e` | — |
| `Left` | `Str s` | — |
| `Center` | `El* e` | The center region is the bar's child; where it lands depends on which sides are filled. |
| `Center` | `Str s` | — |
| `Right` | `El* e` | — |
| `Right` | `Str s` | — |

**用法**（摘自 `examples/story/status_bar.cpp`）

```cpp
        component::StatusBar::New(cx)
            ->Left(component::Button::New(cx, StrL("branch"))
                       ->Ghost()
                       ->WithSize(UiSize::XSmall)
                       ->Icon(IconName::Github)
                       ->Label(StrL("main"))
                       ->Tooltip(StrL("Git branch"))
                       ->OnClick(Listen(cx, &OnBarClick, BarBranch))
                       ->IntoEl())
            ->Left(component::Separator::Vertical(cx)->IntoEl()->H(12))
            ->Left(Div(a)
                       ->FlexRow()
                       ->ItemsCenter()
                       ->Gap(8)
                       ->Child(CountEl(cx, IconName::CircleCheck, th.green,
                                       StrL("0")))
                       ->Child(CountEl(cx, IconName::Info, th.blue, StrL("2"))))
            ->Right(component::Button::New(cx, StrL("position"))
                        ->Ghost()
                        ->WithSize(UiSize::XSmall)
                        ->Label(StrL("Ln 12, Col 34"))
                        ->Tooltip(StrL("Go to Line/Column"))
```

**源码**：`src/ui/status_bar.h`

<a id="breadcrumb"></a>

### `breadcrumb`

面包屑：`Breadcrumb` 做容器，`BreadcrumbItem` 每一项；支持分隔符、首页图标、当前项高亮与点击回调。

**构造**

```cpp
Breadcrumb* Breadcrumb::New(Ctx* cx)
BreadcrumbItem* New(Ctx* cx, Str label)
```

**属性函数（4 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Disabled` | `bool v` | — |
| `OnClick` | `Listener fn` | — |
| `Child` | `BreadcrumbItem* item` | — |
| `Child` | `Str label` | Rust's `impl From<&'static str> for BreadcrumbItem`: a level that does nothing but name itself. |

**用法**（摘自 `examples/story/breadcrumb.cpp`）

```cpp
    StorySectionAdd(def, component::Breadcrumb::New(cx)
                             ->Child(StrL("Home"))
                             ->Child(StrL("Documents"))
                             ->Child(StrL("Projects"))
                             ->IntoEl());
    page->Child(def);

    El* inter = StorySection(
        cx, "Interactive", "Earlier levels can respond to navigation clicks.");
    StorySectionBody(inter)->W(480);
    El* col = Div(a)->FlexCol()->Gap(16)->ItemsCenter();
    // "Home" is a plain level: it names itself and takes no click.
    component::Breadcrumb* trail = component::Breadcrumb::New(cx)
                                       ->Child(Str(kCrumbs[0]));
    for (int i = 1; i < 4; i++) {
        trail->Child(component::BreadcrumbItem::New(cx, Str(kCrumbs[i]))
                         ->OnClick(Listen(cx, &OnCrumb, i)));
    }
    col->Child(trail->IntoEl());
    if (self->clickedItem >= 0) {
        // format!("Selected: {}") as a plain child: it takes the page's own
        // text size and color.
```

**源码**：`src/ui/breadcrumb.h`

## 其他

<a id="speech"></a>

### `speech`

语音输入按钮：接系统语音识别（`SpeechState`），可配语言、期望短语、识别器实现与停留超时；不支持的平台按 `ShowWhenUnsupported` 处理。

Rust 原版说明：Speech input: capture audio, recognize it and hand the text to the caller.  [`SpeechState`] owns a session and [`SpeechButton`], [`SpeechIndicator`] and [`SpeechWaveform`] render it. Recognition and audio capture are both replaceable: implement [`SpeechRecognizer`] to use any speech service and [`AudioInput`] to feed audio from anywhere.  With the `speech` feature, a state without its own recogniz

**构造**

```cpp
SpeechButton* New(Ctx* cx, Entity<SpeechState> state)
SpeechIndicator* New(Ctx* cx, Entity<SpeechState> state)
SpeechWaveform* New(Ctx* cx, Entity<SpeechState> state)
```

**属性函数（11 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Locale` | `Str locale` | Recognize `locale`, a BCP 47 language tag such as `en-US` or `zh-CN`, instead of the system's language. |
| `ExpectedPhrases` | `const Str* phrases, int count` | Favor these names and terms in the next recognition session. |
| `Recognizer` | `const SpeechRecognizer& value` | Recognize speech with `value` instead of the system's. |
| `Input` | `const AudioInput& value` | Capture audio from `value` instead of the microphone. |
| `SystemFallback` | `bool value` | Whether to fall back to the platform's recognizer when no Recognizer is set, default true.  On Windows the system recognizer dictates through Microsoft's online |
| `StopTimeout` | `int ms` | Set how long Stop waits for the recognizer's final result before ending the session with the transcript so far, default 3 seconds. |
| `ShowWhenUnsupported` | `bool show` | Render a disabled button, instead of nothing, when the state has no recognizer on this platform. Default false. |
| `WithSize` | `UiSize s` | — |
| `Disabled` | `bool v` | — |
| `Refine` | `const Style& refinement, uint32_t fields` | Refines the button, e.g. its size or corner radius, to match the controls around it. |
| `Liquid` | `—` | liquid: draw the input as a water surface rather than bars. |

**枚举/外观**

- `SpeechErrorKind`：PermissionDenied / NoInputDevice / Unsupported / Input / Recognizer
- `SpeechStatus`：Idle / Connecting / Recording / Stopping
- `SpeechEventKind`：Started / Partial / Final / Cancelled / Error

**源码**：`src/ui/speech.h`

<a id="touch_selection"></a>

### `touch_selection`

触摸屏选区：长按选中、拖拽手柄调整范围，`EditMenu` 是选中后的操作菜单（复制/粘贴/全选）。

Rust 原版说明：Touch selection: the grab handles and the edit menu a long press leaves behind, drawn over an [`crate::input::Input`] or over the window text selection that [`crate::text::TextView`] takes part in.  Base owns the gesture and the drag; see [`gpui_base::TouchSelectionSnapshot`]. This module draws what Base laid out: a handle at each end of the selection, and a row of commands above it.

**构造**

```cpp
EditMenu* New(Ctx* cx, Str id, Bounds anchor)
TouchSelectionOverlay* New(Ctx* cx, Str id)
```

**属性函数（3 个）**

| 函数 | 参数 | 说明 |
| --- | --- | --- |
| `Item` | `Str label, Listener onClick` | — |
| `Snapshot` | `const TouchSelectionSnapshot& snap` | — |
| `WindowTouchSelectionOverlay` | `Ctx* cx` | Root mounts this after the page: Copy and Select All over the window text selection. Null when there is no touch selection. |

**源码**：`src/ui/touch_selection.h`


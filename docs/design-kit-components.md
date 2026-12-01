# kit 控件参考手册

`src/ui` 的主题化组件逐个说明，供人和 AI 查阅：功能、真实签名、真实用法、相关组件。

通用约定：

- 全部在 `namespace gpui::component`；
- 构造 `Component::New(cx, ...)`，链式 setter，最后 `->IntoEl()` 得到 `El*`；
- 颜色与尺寸来自 `ThemeNow(cx->app)`（`th.background`、`th.foreground`、`th.radius`…），
  不写死；需要局部覆盖时 `->Refine(Style{...}, StyleField...)`；
- 有状态的组件（input、table、chart、tree…）由**调用者**持有状态对象，组件只持指针。

## 索引

- **基础元素**：`label`、`button`、`icon`、`kbd`、`link`、`tag`、`badge`、`avatar`、`separator`、`skeleton`、`shimmer`、`spinner`、`progress`、`empty`
- **输入与选择**：`input`、`checkbox`、`radio`、`switch`、`slider`、`stepper`、`rating`、`select`、`combobox`、`color_picker`、`form`
- **容器与布局**：`group_box`、`sidebar`、`sheet`、`resizable`、`scroll`、`collapsible`、`accordion`、`carousel`、`dock`、`tab`、`toolbar`、`setting`
- **浮层与菜单**：`dialog`、`alert`、`popover`、`hover_card`、`tooltip`、`menu`、`native_menu`、`pagination`、`command`、`notification`、`message_scroller`
- **数据展示**：`table`、`data_table`、`list`、`virtual_list`、`searchable_list`、`tree`、`description_list`、`questionnaire`、`chart`、`diff`、`attachment`、`bubble`、`message`
- **窗口与导航**：`title_bar`、`status_bar`、`breadcrumb`
- **反馈与杂项**：`speech`、`touch_selection`

## 基础元素

### `label`

文本标签：字号/字重/颜色，可带必填标记与帮助图标。

源码说明：Themed label — crates/ui/src/label.rs

**构造**

```cpp
Label* New(Ctx* cx, Str text, const char* file = __builtin_FILE(), int line = __builtin_LINE(), int column = GPUI_CALLER_COLUMN())
```

**链式方法**：`Id(Str value)`、`Secondary(Str s)`、`Masked(bool v)`、`Semibold`、`Font(float px)`、`Highlights(HighlightsMatch matched)`、`Highlights(Str matched, bool prefix = false)`、`TextCenter`、`TextRight`、`LineHeight(float mult)`

**枚举/外观**：HighlightsMatchKind: Prefix / Full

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
```

**同页常见搭配**：`component::Input`、`component::Toggle`、`component::Button`

**源码**：`src/ui/label.h`，画廊 `examples/story/label.cpp`

### `button`

按钮：变体（primary/ghost/danger…）、尺寸、图标、加载态、选中态、禁用态。

源码说明：Themed button — crates/ui/src/button/button.rs

**构造**

```cpp
Button* New(Ctx* cx, Str id)
ButtonIcon* New(Ctx* cx, IconName icon)
ButtonIcon* New(Ctx* cx, component::Icon* icon)
```

**链式方法**：`WithVariant(Button* button, ButtonVariant variant)`、`Primary(Button* button)`、`Secondary(Button* button)`、`Danger(Button* button)`、`Warning(Button* button)`、`Success(Button* button)`、`Info(Button* button)`、`Ghost(Button* button)`、`Link(Button* button)`、`Text(Button* button)`、`Custom(Button* button, const ButtonCustomVariant& variant)`、`Label(Str s)`、`Icon(IconName n)`、`Icon(ButtonIcon* value)`

**枚举/外观**：ButtonRounded: None / Small / Medium / Large / Size；ButtonVariant: Default / Primary / Secondary / Danger / Info / Success / Warning / Ghost；ButtonIconVariant: Icon / Spinner / Progress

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
```

**同页常见搭配**：`component::ProgressCircle`、`component::ButtonIcon`、`component::ButtonGroup`

**源码**：`src/ui/button.h`，画廊 `examples/story/button.cpp`

### `icon`

图标：`IconName` 枚举 + 尺寸/颜色，图标字节码编进运行时。

源码说明：Themed icon wrapper — crates/ui/src/icon.rs

**构造**

```cpp
Icon* New(Ctx* cx, IconName name)
Icon* New(Ctx* cx, IconNamed named)
```

**链式方法**：`View(Ctx* cx, IconName name)`、`Empty(Ctx* cx)`、`Path(Str assetPath)`、`Data(Str svg)`、`Size(float v)`、`Size(UiSize v)`、`Color(Rgba c)`、`Transform(float turns)`、`Rotate(float turns)`

**枚举/外观**：IconSource: Path / Data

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
```

**同页常见搭配**：`component::Button`、`component::ButtonIcon`、`component::DropdownMenu`、`component::PopupMenu`

**源码**：`src/ui/icon.h`，画廊 `examples/story/icon.cpp`

### `kbd`

键盘按键样式（`⌘K` 这类快捷键提示）。

源码说明：Themed kbd — crates/ui/src/kbd.rs

**构造**

```cpp
Kbd* New(Ctx* cx, Str stroke)
Kbd* New(Ctx* cx, Keystroke stroke)
```

**链式方法**：`Label(Ctx* cx, Str label)`、`ForAction(Ctx* cx, uint32_t action, const char* context = nullptr)`、`ForActionAtFocus(Ctx* cx, uint32_t action, FocusHandle focus)`、`Appearance(bool v)`、`Outline`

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
```

**源码**：`src/ui/kbd.h`，画廊 `examples/story/kbd.cpp`

### `link`

超链接文本：下划线、外链图标、点击回调。

源码说明：Themed link — crates/ui/src/link.rs

**构造**

```cpp
Link* New(Ctx* cx, Str id)
```

**链式方法**：`Href(Str s)`、`Text(Str s)`、`Disabled(bool v)`、`OnOpen(Listener fn)`、`Child(El* e)`

**源码**：`src/ui/link.h`

### `tag`

标签：可关闭、可选中、可带图标。

源码说明：Themed tag — crates/ui/src/tag.rs

**构造**

```cpp
Tag* New(Ctx* cx, Str text)
```

**链式方法**：`Primary`、`Secondary`、`Danger`、`Success`、`Warning`、`Info`、`Outline`、`WithSize(UiSize s)`、`Radius(float v)`、`Child(El* e)`

**枚举/外观**：TagVariant: Primary / Secondary / Danger / Success / Warning / Info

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
```

**源码**：`src/ui/tag.h`，画廊 `examples/story/tag.cpp`

### `badge`

徽标：数字、文字或状态点，常用于列表项右侧。

源码说明：Themed badge — crates/ui/src/badge.rs

**构造**

```cpp
Badge* New(Ctx* cx)
```

**链式方法**：`Count(uint64_t n)`、`Max(uint64_t n)`、`Dot`、`Icon(IconName n)`、`Color(Rgba c)`、`WithSize(UiSize s)`、`Child(El* c)`

**枚举/外观**：BadgeKind: Number / Dot / Icon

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
```

**同页常见搭配**：`component::Avatar`

**源码**：`src/ui/badge.h`，画廊 `examples/story/badge.cpp`

### `avatar`

头像；`AvatarGroup` 把多个头像叠成一排，可带在线状态。

源码说明：Themed avatar — crates/ui/src/avatar

**构造**

```cpp
Avatar* New(Ctx* cx)
AvatarGroup* New(Ctx* cx)
```

**链式方法**：`Name(Str s)`、`Src(Str url)`、`Initials(Str s)`、`Bg(Background c)`、`Size(float v)`、`WithSize(UiSize s)`、`Radius(float v)`、`Border(float w, Rgba c)`、`Placeholder(IconName n)`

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
```

**同页常见搭配**：`component::AvatarGroup`

**源码**：`src/ui/avatar.h`，画廊 `examples/story/avatar.cpp`

### `separator`

（暂无摘要）

源码说明：Themed separator — crates/ui/src/separator.rs

**链式方法**：`Vertical(Ctx* cx)`、`Horizontal(Ctx* cx)`、`Dashed`、`Label(Str s)`、`Color(Rgba c)`

**枚举/外观**：SeparatorStyle: Solid / Dashed

**源码**：`src/ui/separator.h`，画廊 `examples/story/separator.cpp`

### `skeleton`

骨架占位块，加载时替代内容。

源码说明：Themed skeleton — crates/ui/src/skeleton.rs

**构造**

```cpp
Skeleton* New(Ctx* cx)
```

**链式方法**：`Secondary`、`W(float v)`、`H(float v)`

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
```

**源码**：`src/ui/skeleton.h`，画廊 `examples/story/skeleton.cpp`

### `shimmer`

骨架屏上的流光动画。

源码说明：Themed text shimmer — crates/ui/src/shimmer.rs

**构造**

```cpp
ShimmerText* New(Ctx* cx, Str text)
```

**枚举/外观**：Kind: Relative / Absolute

**同页常见搭配**：`component::ShimmerStyle`、`component::ShimmerText`、`component::Button`、`component::Marker`、`component::MarkerContent`、`component::Attachment`、`component::AttachmentContent`、`component::AttachmentTitle`

**源码**：`src/ui/shimmer.h`，画廊 `examples/story/shimmer.cpp`

### `spinner`

加载指示器（旋转）。

源码说明：Themed spinner — crates/ui/src/spinner.rs

**构造**

```cpp
Spinner* New(Ctx* cx)
```

**链式方法**：`Speed(float ms)`、`Ease(EaseFn fn)`、`Id(Str v)`、`WithSize(UiSize s)`、`Size(float v)`、`Icon(IconName n)`、`IconData(Str svg)`、`Color(Rgba c)`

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
```

**源码**：`src/ui/spinner.h`，画廊 `examples/story/spinner.cpp`

### `progress`

进度条：确定态百分比、不确定态动画。

源码说明：Themed progress — crates/ui/src/progress

**构造**

```cpp
Progress* New(Ctx* cx)
ProgressCircle* New(Ctx* cx)
```

**链式方法**：`Value(float v)`、`W(float v)`、`H(float v)`、`Loading(bool v)`、`Id(Str v)`、`AccessibilityLabel(Str s)`、`WithSize(UiSize s)`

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
```

**同页常见搭配**：`component::ProgressCircle`

**源码**：`src/ui/progress.h`，画廊 `examples/story/progress.cpp`

### `empty`

空状态：图标 + 标题 + 说明 + 操作。

源码说明：Composable empty states — crates/component/src/empty.rs

**构造**

```cpp
EmptyHeader* New(Ctx* cx)
```

**链式方法**：`Header(EmptyHeader* value)`、`Content(EmptyContent* value)`

**枚举/外观**：EmptyMediaVariant: Default / Icon

**同页常见搭配**：`component::Button`、`component::Link`、`component::Avatar`、`component::Input`、`component::Dialog`

**源码**：`src/ui/empty.h`，画廊 `examples/story/empty.cpp`


## 输入与选择

### `input`

单行输入框：光标、选区、IME、前后缀图标、清空按钮、校验状态。

源码说明：Themed input — crates/ui/src/input

**构造**

```cpp
Input* New(Ctx* cx, Str id, InputState* state)
InputToken* New(Ctx* cx, const InlineTokenContext& context)
SearchPanel* New(Ctx* cx, Str id, InputState* target)
```

**链式方法**：`Label(Str s)`、`List(component::List* suggestions)`、`List(Entity<ListState> list, const ListDelegate& delegate)`、`WithSize(UiSize s)`、`Align(InputAlign v)`、`Disabled(bool v)`、`Readonly(bool v = true)`、`ContentType(InputContentType value)`、`Role(AccessibilityRole role)`、`AccessibilityId(Str id)`、`AriaLabel(Str label)`、`Cleanable(bool v = true)`、`Masked(bool v)`、`MaskToggle(bool v = true)`

**枚举/外观**：AnyInputKind: None / Input / Textarea / Editor / Otp；InputAlign: Left / Center / Right / Start；InputContentType: Name / NamePrefix / GivenName / MiddleName / FamilyName / NameSuffix / Nickname / JobTitle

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
```

**同页常见搭配**：`component::Button`、`component::ListItem`

**源码**：`src/ui/input.h`，画廊 `examples/story/input.cpp`

### `checkbox`

复选框；支持三态（选中/未选中/部分选中）。

源码说明：Themed checkbox — crates/ui/src/checkbox.rs

**构造**

```cpp
Self* New(Ctx* cx, Str id) { Self* self = ArenaNew<Self>(cx->a)
```

**链式方法**：`Indeterminate(bool value = true)`、`Child(El* e)`、`W(float v)`、`Role(AccessibilityRole role)`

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
```

**同页常见搭配**：`component::TextView`

**源码**：`src/ui/checkbox.h`，画廊 `examples/story/checkbox.cpp`

### `radio`

单选组（组内互斥）。

源码说明：Themed radio — crates/ui/src/radio.rs

**构造**

```cpp
RadioGroup* New(Ctx* cx, Str id)
```

**链式方法**：`Child(El* child)`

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
```

**源码**：`src/ui/radio.h`，画廊 `examples/story/radio.cpp`

### `switch`

开关（布尔值），可带标签。

源码说明：Themed switch — crates/ui/src/switch.rs

**构造**

```cpp
Switch* New(Ctx* cx, Str id)
```

**链式方法**：`Label(Str s)`、`AccessibilityLabel(Str s)`、`Checked(bool v)`、`Disabled(bool v)`、`WithSize(UiSize s)`、`Color(Rgba c)`、`Tooltip(Str s)`、`TooltipShowDelay(int ms)`、`FocusRing(bool v)`、`TabIndex(int v)`、`TabStop(bool v)`、`OnClick(Listener fn)`、`OnChange(Listener fn)`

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
```

**源码**：`src/ui/switch.h`，画廊 `examples/story/switch.cpp`

### `slider`

滑块：单值或区间，可带刻度与数值提示。

源码说明：Themed slider — crates/ui/src/slider.rs

**构造**

```cpp
Slider* New(Ctx* cx, Str id, SliderState* state)
```

**链式方法**：`Reverse(bool v = true)`、`Vertical(bool v = true)`、`WithAxis(Axis v)`、`Disabled(bool v = true)`、`TabStop(bool v = true)`、`TabIndex(int v)`、`W(float px)`、`WFill`、`Bg(Rgba c)`、`AccessibilityLabel(Str s)`、`OnChange(Listener fn)`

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
```

**同页常见搭配**：`component::Clipboard`

**源码**：`src/ui/slider.h`，画廊 `examples/story/slider.cpp`

### `stepper`

步骤条：当前步骤、完成态、可点击跳转。

源码说明：Themed stepper — crates/ui/src/stepper

**构造**

```cpp
Stepper* New(Ctx* cx, Str id)
StepperItem* New(Ctx* cx)
```

**链式方法**：`Item(StepperItem* item)`、`SelectedIndex(int i)`、`Layout(Axis v)`、`Vertical`、`TextCenter(bool v)`、`ItemsCenter(bool v = true)`、`Disabled(bool v)`、`WithSize(UiSize s)`、`W(float px)`、`OnClick(Listener fn)`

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
```

**同页常见搭配**：`component::StepperItem`

**源码**：`src/ui/stepper.h`，画廊 `examples/story/stepper.cpp`

### `rating`

星级评分，支持半星与只读。

源码说明：Themed rating — crates/ui/src/rating.rs

**构造**

```cpp
Rating* New(Ctx* cx, Str id)
```

**链式方法**：`Value(int v)`、`Max(int v)`、`Disabled(bool v)`、`Color(Rgba c)`、`WithSize(UiSize s)`、`OnClick(Listener fn)`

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
```

**源码**：`src/ui/rating.h`，画廊 `examples/story/rating.cpp`

### `select`

下拉选择：单选/多选、分组、搜索。

源码说明：Themed select — crates/ui/src/select.rs Rust's Select is a trigger over a SearchableList: the list holds the items, the query and the selection, and the Select is what shows the selection and opens the list. So is this one.

**构造**

```cpp
Select* New(Ctx* cx, Str id, Entity<SearchableListState> state)
Select* New(Ctx* cx, Str id, Entity<SelectState> state)
```

**链式方法**：`AccessibilityLabel(Str s)`、`TitlePrefix(Str s)`、`Empty(El* element)`、`Searchable(InputState* query, Listener onFocus)`、`ScrollBounce(bool v)`、`Multiple(bool v = true)`、`OnMouseDownOut(Listener fn)`、`TriggerBoundsOut(Bounds* bounds)`、`TriggerRefine(const Style& style, uint32_t fields)`、`TriggerRefiner(ElRefiner value)`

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
```

**同页常见搭配**：`component::SelectState`、`component::Input`、`component::Button`

**源码**：`src/ui/select.h`，画廊 `examples/story/select.cpp`

### `combobox`

可输入的下拉选择：输入即过滤，`ComboboxState` 保存查询与选中项。

源码说明：Themed combobox — crates/ui/src/combobox.rs A ComboBox is a Select whose list is always searchable: the same SearchableList underneath, with a query field in the dropdown.

**构造**

```cpp
Combobox* New(Ctx* cx, Str id, Entity<SearchableListState> state, InputState* query)
Combobox* New(Ctx* cx, Str id, Entity<ComboboxState> state)
```

**链式方法**：`SearchPlaceholder(Str s)`、`Multiple(bool v = true)`、`RenderTrigger(void* data, El* (*fn)(Ctx* cx, void* data, const ComboboxTriggerContext* trigger))`、`RenderFooter(void* data, El* (*fn)(Ctx* cx, void* data))`、`RenderEmpty(void* data, El* (*fn)(Ctx* cx, void* data))`、`Refine(const Style& value, uint32_t fields)`、`Refiner(ElRefiner value)`、`MaxSelected(int n)`、`OnQueryFocus(Listener fn)`

**枚举/外观**：ComboboxEventKind: Change / Confirm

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
```

**同页常见搭配**：`component::Button`、`component::ComboboxState`

**源码**：`src/ui/combobox.h`，画廊 `examples/story/combobox.cpp`

### `color_picker`

取色器：色板、色相/饱和度/明度滑条、十六进制输入。

源码说明：Themed color picker — crates/ui/src/color_picker.rs

**构造**

```cpp
ColorPicker* New(Ctx* cx, Str id)
ColorPicker* New(Ctx* cx, Entity<ColorPickerState> state)
ColorSelect* New(Ctx* cx, Entity<ColorPickerState> state)
```

**链式方法**：`Label(Str s)`、`AccessibilityLabel(Str s)`、`Icon(IconName v)`、`WithSize(UiSize s)`、`FeaturedColors(const uint32_t* colors, int n)`、`OnChange(Listener fn)`、`Refine(const Style& s, uint32_t fields)`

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
```

**同页常见搭配**：`component::ColorSelect`

**源码**：`src/ui/color_picker.h`，画廊 `examples/story/color_picker.cpp`

### `form`

表单布局：字段标签、说明文字、错误信息与对齐。

源码说明：Themed form — crates/ui/src/form

**构造**

```cpp
Form* New(Ctx* cx)
```

**链式方法**：`Child(const component::Field& field)`、`Field(Str label, El* control)`、`FieldEl(El* label, El* control)`、`Required(bool v = true)`、`Description(Str s)`、`DescriptionEl(El* e)`、`SpanAll(bool v = true)`、`Visible(bool v)`、`LabelIndent(bool v)`、`Align(FieldAlign v)`、`LabelLayout(Axis axis)`、`Horizontal(bool v = true)`、`Columns(int n)`、`Footer(El* content)`

**枚举/外观**：FieldAlign: Center / Start / End；FieldBuilderKind: None / String / Element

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
```

**同页常见搭配**：`component::SelectState`、`component::Select`、`component::Input`、`component::Textarea`、`component::DatePicker`、`component::Switch`、`component::ColorSelect`、`component::Checkbox`

**源码**：`src/ui/form.h`，画廊 `examples/story/form.cpp`


## 容器与布局

### `group_box`

带标题的边框容器，用来在页面里划分区块。

源码说明：Themed group box — crates/ui/src/group_box.rs

**构造**

```cpp
GroupBox* New(Ctx* cx)
GroupBox* New(Ctx* cx, Str title)
```

**链式方法**：`Id(Str value)`、`Title(El* e)`、`Child(El* e)`、`Footer(El* e)`、`WithVariant(GroupBoxVariant value)`、`Normal`、`Fill`、`Outline`、`Filled(bool v)`、`Refine(const Style& style, uint32_t fields)`、`TitleStyle(const Style& style, uint32_t fields)`、`ContentStyle(const Style& style, uint32_t fields)`、`TitleSemibold(bool v = true)`、`TitlePadX(float px)`

**枚举/外观**：GroupBoxVariant: Normal / Fill / Outline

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
```

**同页常见搭配**：`component::Switch`、`component::Checkbox`、`component::Button`、`component::Radio`、`component::TextView`

**源码**：`src/ui/group_box.h`，画廊 `examples/story/group_box.cpp`

### `sidebar`

侧边栏：可折叠、分组、选中项、图标。

源码说明：Themed sidebar — crates/ui/src/sidebar

**构造**

```cpp
Sidebar* New(Ctx* cx, Str id)
SidebarMenuItem* New(Ctx* cx, Str label)
SidebarGroup* New(Ctx* cx, Str label)
```

**链式方法**：`WithSide(Side v)`、`Collapsible(SidebarCollapsible v)`、`Collapsible(bool v)`、`Collapsed(bool v)`、`Header(El* e)`、`Header(SidebarHeader* e)`、`Footer(El* e)`、`Footer(SidebarFooter* e)`、`Child(SidebarGroup* group)`、`Child(SidebarMenu* menu)`、`Child(SidebarMenuItem* item)`、`Child(SidebarItem item)`、`W(float px)`、`Refine(const Style& v, uint32_t fields)`

**枚举/外观**：SidebarCollapsible: Icon / Offcanvas / None；SidebarWrapperKind: None / Static / Animated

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
```

**同页常见搭配**：`component::DropdownMenu`、`component::PopupMenu`、`component::SidebarMenu`、`component::SidebarMenuItem`、`component::Switch`、`component::Badge`、`component::SidebarHeader`、`component::SidebarFooter`

**源码**：`src/ui/sidebar.h`，画廊 `examples/story/sidebar.cpp`

### `sheet`

侧边滑出面板，常用来放设置或详情。

源码说明：Themed sheet — crates/ui/src/sheet.rs

**链式方法**：`Title(Str s)`、`Title(El* e)`、`Placement(SheetPlacement p)`、`Size(float px)`、`Resizable(bool v = true)`、`Overlay(bool v)`、`OverlayClosable(bool v = true)`、`Open(bool v)`、`Body(El* e)`、`Footer(El* e)`、`Scroll(int id, float y, Listener fn)`、`OnClose(Listener fn)`

**枚举/外观**：SheetPlacement: Left / Top / Right / Bottom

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
```

**同页常见搭配**：`component::Button`、`component::ListItem`、`component::AlertDialog`、`component::Input`、`component::DatePicker`、`component::List`

**源码**：`src/ui/sheet.h`，画廊 `examples/story/sheet.cpp`

### `resizable`

可拖拽分割的两栏（水平/垂直）。

源码说明：Themed resizable panels — crates/component/src/resizable.rs What this design system paints inside a resize handle. Base owns the band, the cursor and the drag (`base/resizable.h`); everything here is appearance. A divider rests as the same hairline it has always been, and answers the pointer with a 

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
```

**同页常见搭配**：`component::Button`

**源码**：`src/ui/resizable.h`，画廊 `examples/story/resizable.cpp`

### `scroll`

滚动容器与自定义滚动条（滚动偏移在调用者状态里）。

源码说明：Themed scroll — crates/ui/src/scroll

**构造**

```cpp
Scrollable* New(Ctx* cx)
Scrollable* New(Ctx* cx, Str id)
Scrollable* New(Ctx* cx, El* element, ScrollAxis axis = ScrollAxis::Both)
```

**源码**：`src/ui/scroll.h`

### `collapsible`

单个可折叠区域（trigger + content），accordion 的单页版本。

源码说明：Themed collapsible — crates/ui/src/collapsible.rs

**构造**

```cpp
Collapsible* New(Ctx* cx)
```

**链式方法**：`W(float v)`、`Gap(float v)`、`Open(bool v)`、`MotionId(Str id)`、`Trigger(El* e)`、`Child(El* e)`、`Content(El* e)`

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
```

**同页常见搭配**：`component::Button`、`component::Tag`、`component::GroupBox`、`component::Progress`、`component::Checkbox`、`component::Avatar`

**源码**：`src/ui/collapsible.h`，画廊 `examples/story/collapsible.cpp`

### `accordion`

可折叠的分组面板：标题行 + 内容区，可单开或多开。

源码说明：Themed accordion — crates/ui/src/accordion.rs

**构造**

```cpp
Accordion* New(Ctx* cx, Str id)
AccordionItem* New(Ctx* cx)
```

**链式方法**：`Multiple(bool v)`、`Bordered(bool v)`、`Disabled(bool v)`、`WithSize(UiSize s)`、`Item(AccordionItem* it)`、`OnToggle(Listener fn)`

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
```

**同页常见搭配**：`component::Tag`、`component::AccordionItem`、`component::Switch`、`component::Checkbox`

**源码**：`src/ui/accordion.h`，画廊 `examples/story/accordion.cpp`

### `carousel`

轮播：`CarouselState` 保存当前页，内容区由 `CarouselContent` 提供。

源码说明：Carousel — crates/component/src/carousel.

**构造**

```cpp
Carousel* New(Ctx* cx, Str id, Entity<CarouselState> state)
CarouselContent* New(Ctx* cx, Entity<CarouselState> state)
CarouselItem* New(Ctx* cx, Str id, int index, Entity<CarouselState> state)
```

**链式方法**：`AccessibilityLabel(Str value)`、`FocusRing(bool enabled)`、`Child(El* child)`、`Refine(const Style& value, uint32_t fields)`

**同页常见搭配**：`component::Button`

**源码**：`src/ui/carousel.h`，画廊 `examples/story/carousel.cpp`

### `dock`

可停靠面板布局：分割、拖拽、标签页、最大化，`DockArea` 是根。

源码说明：Themed dock — crates/ui/src/dock DockArea renders a DockState: the centre item, the three Docks around it, and for every tab group a TabBar whose tabs can be dragged into another group or onto its edge to split it.

**构造**

```cpp
DragPanelPreview* New(Ctx* cx, const PanelView* panel)
DockArea* New(Ctx* cx, Str id, Entity<DockState> state)
```

**同页常见搭配**：`component::DockSkin`、`component::DockArea`

**源码**：`src/ui/dock.h`，画廊 `examples/story/dock.cpp`

### `tab`

标签页：下划线/胶囊两种外观，`Tabs` + `Tab` 组合。

源码说明：Themed tabs — crates/ui/src/tab Rust splits this in two: `Tab` is one tab and `TabBar` is the strip that holds them and hands each one the variant, the size and its index. `component::Tabs` remains a compatibility alias for the source-named `TabBar`.

**构造**

```cpp
Tab* New(Ctx* cx)
Tab* New(Ctx* cx, Str label)
TabBar* New(Ctx* cx)
```

**链式方法**：`Label(Str value)`、`AriaLabel(Str value)`、`Icon(IconName value)`、`Prefix(El* value)`、`Suffix(El* value)`、`Child(El* value)`、`Disabled(bool value = true)`、`Selected(bool value = true)`、`OnClick(Listener value)`、`WithVariant(TabVariant value)`、`Outline`、`Pill`、`Segmented`、`Underline`

**枚举/外观**：TabVariant: Tab / Outline / Pill / Segmented / Underline / Folder

**源码**：`src/ui/tab.h`

### `toolbar`

工具栏容器：把按钮/输入按组排列。

源码说明：Themed toolbar — crates/component/src/toolbar.rs A transparent horizontal container for commands in a window, pane or section; the surrounding header or surface owns its background and border. Behavior (the toolbar role, roving Left/Right focus) is Base's (`base/toolbar.h`); this adds density. `Chil

**构造**

```cpp
Toolbar* New(Ctx* cx, Str id)
ToolbarGroup* New(Ctx* cx, Str id)
```

**链式方法**：`Disabled(bool value)`、`Content(El* content)`、`Contents(El* const* contents, int count)`、`WithSize(UiSize value)`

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
```

**同页常见搭配**：`component::Button`、`component::Toggle`、`component::SelectState`、`component::ComboboxState`、`component::ToolbarGroup`、`component::ButtonIcon`、`component::Select`、`component::Input`

**源码**：`src/ui/toolbar.h`，画廊 `examples/story/toolbar.cpp`

### `setting`

设置项行：标题 + 说明 + 右侧控件（开关/下拉/输入）。

源码说明：Themed settings — crates/ui/src/setting Rust's Settings is a sidebar of pages, each page a list of groups, each group a list of items; an item is a title, a description and a field, and the search box at the top of the sidebar filters the whole tree by what an item says. The field is built from the 

**构造**

```cpp
SettingSection* New(Ctx* cx, Str heading)
Settings* New(Ctx* cx, Str id, Entity<SettingsState> state = {})
```

**枚举/外观**：SettingFieldType: Element / Switch / Checkbox / Input / NumberInput / Dropdown

**源码**：`src/ui/setting.h`


## 浮层与菜单

### `dialog`

模态对话框：标题/描述/内容/底部按钮，带遮罩与焦点陷阱。

源码说明：Themed dialog — crates/ui/src/dialog

**构造**

```cpp
Dialog* New(Ctx* cx)
DialogContent* New(Ctx* cx)
DialogHeader* New(Ctx* cx)
```

**链式方法**：`Title(Str s)`、`Description(Str s)`、`Open(bool v)`、`Body(El* e)`、`Surface(El* e)`、`W(float px)`、`H(float px)`、`MarginTop(float px)`、`Centered`、`Entrance(DialogEntrance value)`、`Overlay(bool v)`、`OverlayClosable(bool v)`、`Keyboard(bool v)`、`Layer(int ix)`

**枚举/外观**：DialogEntrance: SlideDown / Fade / FadeSlide / None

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
```

**同页常见搭配**：`component::Button`、`component::Input`、`component::Select`、`component::DatePicker`、`component::Scrollable`、`component::TextView`、`component::DataTable`、`component::SelectState`

**源码**：`src/ui/dialog.h`，画廊 `examples/story/dialog.cpp`

### `alert`

页内提示条，四种语气（info/success/warning/error），可带关闭按钮。

源码说明：Themed alert — crates/ui/src/alert.rs

**构造**

```cpp
Alert* New(Ctx* cx, Str id, Str message)
```

**链式方法**：`Info(Ctx* cx, Str id, Str message)`、`Success(Ctx* cx, Str id, Str message)`、`Warning(Ctx* cx, Str id, Str message)`、`Error(Ctx* cx, Str id, Str message)`、`Title(Str s)`、`Icon(IconName n)`、`Markdown(bool v = true)`、`Content(El* e)`、`Banner`、`Visible(bool v)`、`OnClose(Listener fn)`、`WithSize(UiSize s)`

**枚举/外观**：AlertVariant: Default / Info / Success / Warning / Error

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
```

**源码**：`src/ui/alert.h`，画廊 `examples/story/alert.cpp`

### `popover`

点击触发的浮层，带锚点定位与外部点击关闭。

源码说明：Themed popover — crates/ui/src/popover.rs

**构造**

```cpp
Popover* New(Ctx* cx, Str id)
```

**链式方法**：`Trigger(El* e)`、`Trigger(component::Button* triggerBtn)`、`Content(El* e)`、`ContentBuilder(El* (*fn)(void* user, Ctx* cx), void* user)`、`Appearance(bool v)`、`RefineWith(ElRefiner r)`、`Open(bool v)`、`DefaultOpen(bool v)`、`Button(MouseButton b)`、`Anchor(PopupAnchor v)`、`Offset(float v)`、`Arrow(bool v)`、`OverlayClosable(bool v)`、`OnOpenChange(Listener fn)`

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
```

**同页常见搭配**：`component::Notification`、`component::ListItem`、`component::Button`、`component::Input`、`component::List`、`component::PopupMenu`、`component::DropdownMenu`、`component::Checkbox`

**源码**：`src/ui/popover.h`，画廊 `examples/story/popover.cpp`

### `hover_card`

悬停弹出的富内容卡片（比 tooltip 重，可交互）。

源码说明：Themed hover card — crates/ui/src/hover_card.rs

**构造**

```cpp
HoverCard* New(Ctx* cx)
HoverCard* New(Ctx* cx, Str id)
```

**链式方法**：`Trigger(El* e)`、`Content(El* e)`、`ContentBuilder(El* (*fn)(void* user, Ctx* cx), void* user)`、`Open(bool v)`、`OpenDelay(int ms)`、`CloseDelay(int ms)`、`OnOpenChange(Listener fn)`、`Anchor(HoverCardAnchor a)`、`TriggerStyle(const Style& s, uint32_t fields)`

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
```

**同页常见搭配**：`component::Link`、`component::Avatar`、`component::Button`

**源码**：`src/ui/hover_card.h`，画廊 `examples/story/hover_card.cpp`

### `tooltip`

悬停提示：单行文本或富内容，边界自动翻转。

源码说明：Themed tooltip — crates/ui/src/tooltip.rs

**构造**

```cpp
Tooltip* New(Ctx* cx, Str text)
```

**链式方法**：`MaxW(float value)`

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
```

**同页常见搭配**：`component::Button`、`component::Checkbox`、`component::Radio`、`component::Switch`、`component::Clipboard`

**源码**：`src/ui/tooltip.h`，画廊 `examples/story/tooltip.cpp`

### `menu`

下拉菜单：分组、勾选项、子菜单、快捷键提示、禁用项。

源码说明：Themed menu — crates/ui/src/menu

**构造**

```cpp
PopupMenu* New(Ctx* cx, Str id)
PopupMenu* New(Ctx* cx, Str id, Entity<PopupMenuState> state)
DropdownMenu* New(Ctx* cx, Str id)
```

**枚举/外观**：PopupMenuItem: Item / Separator / Label / ElementItem / Submenu

**同页常见搭配**：`component::PopupMenu`、`component::Icon`、`component::ContextMenu`、`component::DropdownMenu`、`component::Button`

**源码**：`src/ui/menu.h`，画廊 `examples/story/menu.cpp`

### `native_menu`

系统原生菜单（macOS 顶栏、Windows 窗口菜单）。

源码说明：A menu the OS draws — crates/ui/src/native_menu Unlike component::PopupMenu, which is drawn into the window and clipped to it, a native menu is the operating system's own and can extend past the window edge. Where a platform has no menu of its own (X11, the browser, iOS, Android), Show draws a Popup

**构造**

```cpp
NativeMenu* New(Ctx* cx)
```

**链式方法**：`Menu(Str label, int64_t id)`、`MenuWithCheck(Str label, bool checked, int64_t id)`、`MenuWithIcon(Str label, IconName icon, int64_t id)`、`MenuWithIcon(Str label, component::Icon* icon, int64_t id)`、`Separator`、`Submenu(Str label, NativeMenu* menu)`、`OnSelect(Listener l)`

**枚举/外观**：NativeMenuItemKind: Item / Separator / Submenu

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
```

**同页常见搭配**：`component::Button`

**源码**：`src/ui/native_menu.h`，画廊 `examples/story/native_menu.cpp`

### `pagination`

分页器：页码、上一页/下一页、总页数。

源码说明：Themed pagination — crates/ui/src/pagination.rs

**构造**

```cpp
Pagination* New(Ctx* cx, int64_t page, int64_t total)
```

**链式方法**：`Id(Str s)`、`CurrentPage(int64_t page)`、`TotalPages(int64_t pages)`、`VisiblePages(int64_t n)`、`Compact(bool v = true)`、`Disabled(bool v)`、`WithSize(UiSize s)`、`OnChange(Listener fn)`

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
```

**源码**：`src/ui/pagination.h`，画廊 `examples/story/pagination.cpp`

### `command`

命令面板：搜索框 + 分组命令 + 快捷键提示，常用于 Cmd+K。

源码说明：Themed command palette — crates/ui/src/command A search field over a filtered list of commands: groups, separators, keybinding hints and keyboard navigation. Rust splits it in two — `Command` owns the entries and the rendering policy and is pushed into `CommandState` on every render, and `CommandSta

**构造**

```cpp
Command* New(Ctx* cx, Str id, Entity<CommandState> state)
```

**链式方法**：`Entries(const CommandEntry* entries, int n)`、`Items(const CommandItem* items, int n)`、`Searchable(bool v)`、`Filterable(bool v)`、`HighlightMatches(bool v = true)`、`Placeholder(Str s)`、`Empty(El* e)`、`Header(El* e)`、`Header(El* (*build)(Ctx* cx, const CommandState* s))`、`Footer(El* e)`、`MaxH(float v)`、`Bordered(bool v)`、`ScrollBounce(bool v)`、`W(float v)`

**枚举/外观**：CommandEntryKind: Item / Group / Separator；CommandRowKind: Heading / Item / Separator；CommandEventKind: Query / Select / Confirm / Cancel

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
```

**同页常见搭配**：`component::Kbd`、`component::Dialog`、`component::Button`

**源码**：`src/ui/command.h`，画廊 `examples/story/command.cpp`

### `notification`

应用内通知堆栈（Toast 的容器与生命周期）。

源码说明：Themed notification — crates/ui/src/notification.rs

**构造**

```cpp
NotificationList* New(Ctx* cx, Entity<NotificationListState> state)
```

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
```

**同页常见搭配**：`component::Button`、`component::TextView`

**源码**：`src/ui/notification.h`，画廊 `examples/story/notification.cpp`

### `message_scroller`

消息列表滚动器：贴底、加载更早、滚动到底按钮。

源码说明：Themed message scroller — crates/ui/src/message_scroller.rs

**构造**

```cpp
MessageScroller* New(Ctx* cx, Str id, Entity<MessageScrollerState> state, MessageScrollerRowFn renderer, void* user)
```

**链式方法**：`H(float px)`、`Scrollbar(bool value)`、`JumpButton(bool value)`、`WithJumpButtonLabel(Str label)`、`WithContentStyle(const Style& s, uint32_t fields)`、`WithListStyle(const Style& s, uint32_t fields)`、`WithRowStyle(const Style& s, uint32_t fields)`、`WithJumpButtonStyle(const Style& s, uint32_t fields)`、`WithJumpButtonRenderer(MessageScrollerButtonFn fn)`、`WithJumpButtonTransition(float ms)`、`WithBottomFade(Rgba color)`、`Refine(const Style& s, uint32_t fields)`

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
```

**同页常见搭配**：`component::Bubble`、`component::Marker`、`component::MarkerContent`、`component::Message`、`component::MessageContent`、`component::Button`、`component::Input`

**源码**：`src/ui/message_scroller.h`，画廊 `examples/story/message_scroller.cpp`


## 数据展示

### `table`

表格：表头、行、单元格、选中、虚拟化滚动。

源码说明：Themed table — crates/ui/src/table

**构造**

```cpp
Table* New(Ctx* cx, Str id)
DataTable* New(Ctx* cx, Str id, Entity<TableState> state)
TableCellEl* New(Ctx* cx)
```

**链式方法**：`WithSize(UiSize s)`、`AccessibilityLabel(Str s)`、`Bordered(bool v = true)`、`Child(TableGroup* g)`、`Child(TableCaption* c)`

**枚举/外观**：ColumnFixed: Left / Right；TableAlign: Left / Center / Right；TableGroupKind: Header / Body / Footer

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
```

**同页常见搭配**：`component::Tag`、`component::TableHead`、`component::TableCell`、`component::TableHeader`、`component::TableRow`、`component::TableBody`、`component::TableFooter`、`component::TableCaption`

**源码**：`src/ui/table.h`，画廊 `examples/story/table.cpp`

### `data_table`

表格的数据模型层：列定义、排序、行选择，table 组件消费它。

源码说明：UI data-table behavior — crates/ui/src/table/data_table.rs. The behavior implementation remains shared with the unstyled table primitive during extraction; UI consumers use this canonical module.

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
```

**同页常见搭配**：`component::Spinner`

**源码**：`src/ui/data_table.h`，画廊 `examples/story/data_table.cpp`

### `list`

列表容器：分组、选中、空态、加载态；行内容由调用者提供。

源码说明：Themed list — crates/ui/src/list

**构造**

```cpp
List* New(Ctx* cx, Str id, Entity<ListState> state)
ListItem* New(Ctx* cx, El* child)
```

**链式方法**：`WithDelegate(const ListDelegate& value)`、`Sections(const int* counts, int n)`、`Count(int n)`、`Items(void* data, ListItem* (*fn)(Ctx*, void*, int section, int row, int entry))`、`Headers(El* (*headerFn)(Ctx*, void*, int), El* (*footerFn)(Ctx*, void*, int) = nullptr)`、`Searchable(InputState* search, Listener onFocus)`、`SearchPlaceholder(Str value)`、`WithSize(UiSize value)`、`ScrollbarVisible(bool value)`、`ScrollBounce(bool value)`、`Padding(float value)`、`Loading(El* e)`、`Initial(El* e)`、`Empty(El* e)`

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
```

**同页常见搭配**：`component::ListItem`

**源码**：`src/ui/list.h`，画廊 `examples/story/list.cpp`

### `virtual_list`

虚拟滚动列表：只构建可见行，行高固定或可变。

源码说明：Themed virtual list — crates/ui/src/virtual_list.rs

**构造**

```cpp
VirtualList* New(Ctx* cx, int count)
```

**链式方法**：`Id(Str v)`、`RowH(float v)`、`ViewH(float v)`、`ScrollY(float v)`、`ScrollX(float v)`、`Sizes(const float* v)`、`MeasureRows(uint8_t* flags)`、`Handle(VirtualListScrollHandle* h)`、`Scroll(int id, Listener onScroll)`、`Axis(ScrollAxis v)`、`Pad(float v)`、`Row(El* (*fn)(Ctx*, int))`、`Row(VirtualRowFn fn, void* user)`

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
```

**源码**：`src/ui/virtual_list.h`，画廊 `examples/story/virtual_list.cpp`

### `searchable_list`

带搜索框的列表：输入过滤 + 键盘上下选择。

源码说明：Themed searchable list — crates/ui/src/searchable_list The machinery behind a Select and a ComboBox: a list with a query field, items in sections, one or many of them selected, and the hooks that decide what a click on a row changes. Rust makes it a delegate over a ListState; the items are the calle

**构造**

```cpp
SearchableList* New(Ctx* cx, Str id, Entity<SearchableListState> st, InputState* query)
SearchableGroup* New(Str title)
SearchableVec* New(const SearchableListItem* items, int nItems)
```

**链式方法**：`OnQueryFocus(Listener fn)`、`Empty(El* e)`、`W(float v)`、`MaxH(float v)`、`InSelect(bool v)`、`ScrollBounce(bool v)`

**枚举/外观**：SearchableListMode: Single / Multi；SearchableListChangeKind: Select / Deselect

**源码**：`src/ui/searchable_list.h`

### `tree`

树形控件：展开/折叠、选中、异步加载子节点。

源码说明：Themed tree — crates/ui/src/tree.rs crates/ui's Tree is the base tree with the gallery's row: an indent per depth, a chevron for a folder, an icon and a label. The rows come from a TreeState and only the visible ones are built, which is what makes it a virtualized tree rather than a list of every no

**构造**

```cpp
Tree* New(Ctx* cx, Str id, Entity<TreeState> state)
```

**链式方法**：`H(float v)`、`Icons(bool v)`、`ScrollBounce(bool v)`、`ContextMenu(TreeContextMenuFn fn, void* user = nullptr)`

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
```

**同页常见搭配**：`component::Button`、`component::Label`

**源码**：`src/ui/tree.h`，画廊 `examples/story/tree.cpp`

### `description_list`

键值对列表，用于详情页（左标签右值）。

源码说明：Themed description list — crates/ui/src/description_list.rs

**构造**

```cpp
DescriptionList* New(Ctx* cx)
```

**链式方法**：`Horizontal(Ctx* cx)`、`Vertical(Ctx* cx)`、`Item(Str label, Str value, int span = 1)`、`Item(DescriptionText label, DescriptionText value, int span = 1)`、`ItemEl(Str label, El* value, int span = 1)`、`Child(const DescriptionItem& item)`、`Separator`、`Columns(int n)`、`LabelWidth(float w)`、`Bordered(bool v)`、`Layout(Axis axis)`、`Vertical(bool v = true)`、`WithSize(UiSize s)`

**枚举/外观**：DescriptionTextKind: String / Text / AnyElement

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
```

**同页常见搭配**：`component::TextView`

**源码**：`src/ui/description_list.h`，画廊 `examples/story/description_list.cpp`

### `questionnaire`

问卷/多步表单：题目、选项、进度与提交。

源码说明：Themed questionnaire — crates/component/src/questionnaire/ Composable questionnaire parts over `base/questionnaire.h`, following the ReUI `base-nova` questionnaire skin. The behavior — answers, validation, navigation, focus and shortcuts — lives in base; the public names are the same on both sides, 

**构造**

```cpp
Questionnaire* New(Ctx* cx, Entity<QuestionnaireState> state)
QuestionnaireProgress* New(Ctx* cx, Entity<QuestionnaireState> state)
QuestionnaireTitle* New(Ctx* cx, Entity<QuestionnaireState> state, Str item)
```

**同页常见搭配**：`component::Button`、`component::Kbd`、`component::DialogHeader`、`component::DialogTitle`、`component::DialogDescription`、`component::DialogFooter`、`component::DialogClose`、`component::Dialog`

**源码**：`src/ui/questionnaire.h`，画廊 `examples/story/questionnaire.cpp`

### `chart`

图表：Area/Line/Bar/Candlestick/Radar/Pie/Sankey，数据是 `ChartSeries`，hover 带 tooltip。

源码说明：Themed charts — crates/ui/src/chart

**构造**

```cpp
PieChart* New(Ctx* cx, const char* file = __builtin_FILE(), int line = __builtin_LINE())
AreaChart* New(Ctx* cx, const float* ys, int n, const char* file = __builtin_FILE(), int line = __builtin_LINE())
AreaChart* New(Ctx* cx, const double* ys, int n, const char* file = __builtin_FILE(), int line = __builtin_LINE())
```

**枚举/外观**：ChartKind: Area / Line / Bar / Candlestick / Radar；BarAlign: Bottom / Top / Left / Right；Kind: Text / Element

**同页常见搭配**：`component::PieChart`、`component::AreaChart`、`component::RadarChart`、`component::BarChart`、`component::LineChart`、`component::CandlestickChart`、`component::SankeyChart`、`component::SankeyLabel`

**源码**：`src/ui/chart.h`，画廊 `examples/story/chart.cpp`

### `diff`

文本 diff 视图：行级与字级差异，`DiffState` 保存两侧内容与折叠状态。

源码说明：Readonly patch viewer — crates/component/src/diff. One DiffFile per change, one DiffState for every file, Diff paints them.

**构造**

```cpp
Diff* New(Ctx* cx, Entity<DiffState> state)
```

**链式方法**：`LineNumber(bool v)`、`SyntaxHighlight(bool v)`、`HeaderVisible(bool v)`、`HoverHighlight(DiffHoverHighlight v)`、`HunkSeparator(DiffHunkSeparator v)`、`ChangeIndicator(DiffChangeIndicator v)`、`ChangeBackground(bool v)`、`SoftWrap(bool v)`、`SplitRatio(float ratio)`、`Annotations(const DiffAnnotation* items, int count)`、`RenderAnnotation(El* (*fn)(Ctx*, const DiffAnnotation*, void*), void* user)`、`Decorations(const DiffDecoration* items, int count)`、`SpanHighlights(const DiffSpanHighlight* items, int count)`、`GutterMarkers(const DiffGutterMarker* items, int count)`

**枚举/外观**：DiffSide: Original / Modified；DiffMode: Split / Unified；DiffFileStatus: Added / Deleted / Modified / Renamed / Copied / Unchanged / Conflicted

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
```

**同页常见搭配**：`component::Button`、`component::DiffLinePosition`、`component::PopupMenu`、`component::DropdownMenu`、`component::DiffDecoration`、`component::DiffLineRange`、`component::DiffGutterMarker`

**源码**：`src/ui/diff.h`，画廊 `examples/story/diff.cpp`

### `attachment`

附件卡片：媒体缩略图、标题、大小与操作按钮。

源码说明：Themed attachment card — crates/ui/src/attachment.rs

**构造**

```cpp
AttachmentMedia* New(Ctx* cx)
AttachmentTitle* New(Ctx* cx, Str text)
AttachmentDescription* New(Ctx* cx, Str text)
```

**链式方法**：`OnClick(Listener handler)`、`OnRemove(Listener handler)`、`OnRetry(Listener handler)`、`Progress(float percent)`、`Tooltip(Str text)`、`Status(AttachmentStatus value)`、`WithAxis(Axis value)`、`Media(AttachmentMedia* value)`、`Content(AttachmentContent* value)`、`Actions(AttachmentActions* value)`、`WithSize(UiSize value)`

**枚举/外观**：AttachmentStatus: Pending / Uploading / Processing / Failed / Complete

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
```

**同页常见搭配**：`component::AttachmentMedia`、`component::Icon`、`component::AttachmentContent`、`component::AttachmentTitle`、`component::AttachmentDescription`、`component::AttachmentGroup`、`component::ShimmerStyle`、`component::AttachmentActions`

**源码**：`src/ui/attachment.h`，画廊 `examples/story/attachment.cpp`

### `bubble`

对话气泡（聊天界面的一侧、带尾角）。

源码说明：Themed chat bubble — crates/ui/src/bubble.rs

**构造**

```cpp
Bubble* New(Ctx* cx)
```

**链式方法**：`Alignment(MessageAlignment value)`、`WithVariant(BubbleVariant value)`、`Content(BubbleContent* value)`、`Reactions(BubbleReactions* value)`、`Child(El* e)`、`Refine(const Style& s, uint32_t fields)`

**枚举/外观**：BubbleVariant: Filled / Secondary / Muted / Tinted / Outline / Ghost / Destructive；BubbleReactionSide: Top / Bottom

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
```

**同页常见搭配**：`component::BubbleReactions`、`component::Button`、`component::BubbleGroup`、`component::BubbleContent`、`component::Link`、`component::Collapsible`、`component::Popover`

**源码**：`src/ui/bubble.h`，画廊 `examples/story/bubble.cpp`

### `message`

消息条目：角色、内容、时间与操作。

源码说明：Themed chat message — crates/ui/src/message.rs

**链式方法**：`Role(RoleOverride value)`、`Alignment(MessageAlignment value)`、`WithStackStyle(const Style& s, uint32_t fields)`、`Avatar(El* avatarEl)`、`AvatarSlot(MessageAvatar* value)`、`Header(MessageHeader* value)`、`Content(MessageContent* value)`、`Footer(MessageFooter* value)`

**枚举/外观**：MessageAlignment: Start / End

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
```

**同页常见搭配**：`component::Avatar`、`component::Bubble`、`component::MessageAvatar`、`component::MessageHeader`、`component::MessageContent`、`component::MessageFooter`、`component::Button`、`component::Attachment`

**源码**：`src/ui/message.h`，画廊 `examples/story/message.cpp`

### `pagination`

分页器：页码、上一页/下一页、总页数。

源码说明：Themed pagination — crates/ui/src/pagination.rs

**构造**

```cpp
Pagination* New(Ctx* cx, int64_t page, int64_t total)
```

**链式方法**：`Id(Str s)`、`CurrentPage(int64_t page)`、`TotalPages(int64_t pages)`、`VisiblePages(int64_t n)`、`Compact(bool v = true)`、`Disabled(bool v)`、`WithSize(UiSize s)`、`OnChange(Listener fn)`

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
```

**源码**：`src/ui/pagination.h`，画廊 `examples/story/pagination.cpp`


## 窗口与导航

### `title_bar`

窗口标题栏：标题、图标、窗口按钮，可自绘。

源码说明：Themed title bar — crates/ui/src/title_bar.rs

**构造**

```cpp
TitleBar* New(Ctx* cx)
```

**链式方法**：`Child(El* e)`、`OnCloseWindow(Listener listener)`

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
```

**源码**：`src/ui/title_bar.h`

### `status_bar`

窗口底部状态栏：左右两段内容。

源码说明：Themed status bar — crates/ui/src/status_bar.rs

**构造**

```cpp
StatusBar* New(Ctx* cx)
```

**链式方法**：`Left(El* e)`、`Left(Str s)`、`Center(El* e)`、`Center(Str s)`、`Right(El* e)`、`Right(Str s)`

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
```

**同页常见搭配**：`component::Button`、`component::ProgressCircle`

**源码**：`src/ui/status_bar.h`，画廊 `examples/story/status_bar.cpp`

### `breadcrumb`

面包屑导航：`Breadcrumb` 容器 + `BreadcrumbItem` 项。

源码说明：Themed breadcrumb — crates/ui/src/breadcrumb.rs

**构造**

```cpp
Breadcrumb* New(Ctx* cx)
BreadcrumbItem* New(Ctx* cx, Str label)
```

**链式方法**：`Child(BreadcrumbItem* item)`、`Child(Str label)`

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
```

**同页常见搭配**：`component::BreadcrumbItem`

**源码**：`src/ui/breadcrumb.h`，画廊 `examples/story/breadcrumb.cpp`


## 反馈与杂项

### `speech`

语音输入按钮（接系统语音识别）。

源码说明：Speech input — crates/ui/src/speech/ Capture audio, recognize it and hand the text to the caller. SpeechState owns a session and SpeechButton, SpeechIndicator and SpeechWaveform render it. Recognition and audio capture are both replaceable: fill a SpeechRecognizer to use any speech service and an Au

**构造**

```cpp
SpeechButton* New(Ctx* cx, Entity<SpeechState> state)
SpeechIndicator* New(Ctx* cx, Entity<SpeechState> state)
SpeechWaveform* New(Ctx* cx, Entity<SpeechState> state)
```

**枚举/外观**：SpeechErrorKind: PermissionDenied / NoInputDevice / Unsupported / Input / Recognizer；SpeechStatus: Idle / Connecting / Recording / Stopping；SpeechEventKind: Started / Partial / Final / Cancelled / Error

**同页常见搭配**：`component::SpeechWaveform`、`component::SpeechButton`、`component::Input`

**源码**：`src/ui/speech.h`，画廊 `examples/story/speech.cpp`

### `touch_selection`

触摸屏选区的辅助逻辑（长按、拖拽手柄）。

源码说明：Themed touch-selection overlay — crates/ui/src/touch_selection. Base owns the gesture and the drag. This module draws the edit menu a long press leaves over the window text selection. Root mounts one per window after the content, so the menu floats above whatever was selected. Handles are painted by

**构造**

```cpp
EditMenu* New(Ctx* cx, Str id, Bounds anchor)
TouchSelectionOverlay* New(Ctx* cx, Str id)
```

**源码**：`src/ui/touch_selection.h`


## 附：`src/ui` 里不是控件的东西

- `clipboard`：剪贴板访问（文本/图片）
- `component_traits`：组件通用 trait 的 C++ 对应（Render/尺寸等）
- `diff_width_data`：diff 视图的宽度数据
- `element_ext`：gpui 元素上的扩展方法
- `global_state`：kit 的全局状态：主题、locale、焦点等
- `grid_layout`：CSS grid 布局的便捷函数
- `highlighter`：代码高亮器
- `history`：撤销/重做历史
- `i18n`：文案与 locale 数据
- `index_path`：树/表的索引路径类型
- `inspector`：调试用元素检查器
- `lib`：组件总入口：包含所有 ui 头并声明 Init
- `live_region`：无障碍实时区域（读屏播报）
- `marker`：内部标记类型
- `notification_settings`：通知的设置项
- `plot`：无样式绘图原语（刻度、比例尺、hover 跟踪）
- `popup_menu`：菜单弹出层底层实现，menu 用它
- `root`：根视图：承载 Deferred 浮层、全局快捷键与模态栈
- `sankey`：桑基图的数据结构
- `sheet_settings`：sheet 的设置项
- `sizing`：UiSize 等尺寸类型
- `styled`：样式共享类型
- `syntax`：语法高亮器，TextView 使用
- `text`：TextView 的主题封装
- `theme`：Theme / ThemeTokens / ThemeNow / ThemeSet
- `time`：时间与日期工具
- `window_border`：窗口装饰绘制（客户端标题栏、边框、阴影）
- `window_ext`：窗口上的扩展方法

## 画廊页面索引

`examples/story/` 的每一页和它用到的组件。查某个组件“长什么样”时，
先在上一节找到它，再到这张表里找所属页面，然后 `bun cmd/build.ts -rel story`。

| 页面 | 用到的组件 |
| --- | --- |
| `accordion` | `AccordionItem`、`Tag`、`AccordionStyle`、`Switch`、`Checkbox`、`Accordion` |
| `alert` | `Alert` |
| `alert_dialog` | `AlertDialog`、`ButtonVariant`、`Button` |
| `attachment` | `AttachmentMedia`、`Icon`、`AttachmentContent`、`AttachmentTitle`、`AttachmentDescription`、`Attachment`、`AttachmentStatus`、`AttachmentGroup` |
| `avatar` | `Avatar`、`AvatarGroup` |
| `badge` | `Avatar`、`Badge` |
| `breadcrumb` | `Breadcrumb`、`BreadcrumbItem` |
| `bubble` | `Bubble`、`MessageAlignment`、`BubbleVariant`、`BubbleReactions`、`Button`、`BubbleReactionSide`、`BubbleGroup`、`BubbleContent` |
| `button` | `ButtonGroupEvent`、`Button`、`ButtonIcon`、`ProgressCircle`、`ButtonVariant`、`ButtonGroup` |
| `calendar` | `Calendar`、`ScrollableElement` |
| `carousel` | `CarouselState`、`Button` |
| `chart` | `Icon`、`plot`、`ChartFormatValue`、`PieChart`、`AreaChart`、`RadarChart`、`RadarLabel`、`BarChart` |
| `checkbox` | `Checkbox`、`TextView` |
| `clipboard` | `ClipboardEvent`、`Clipboard`、`Input` |
| `collapsible` | `Button`、`Tag`、`Collapsible`、`GroupBox`、`Progress`、`Checkbox`、`Avatar` |
| `color_picker` | `ColorPicker`、`ColorSelect` |
| `combobox` | `SearchableItem`、`ComboboxState`、`SearchableListState`、`Button`、`Combobox` |
| `command` | `CommandItem`、`CommandEntry`、`CommandEntryOf`、`CommandGroup`、`CommandSeparatorEntry`、`CommandState`、`CommandEvent`、`Keystroke` |
| `data_table` | `PopupMenu`、`TableColumn`、`BindClick`、`ColumnFixed`、`TableGroupCell`、`DataTable`、`Spinner` |
| `date_picker` | `DatePickerState`、`DatePickerEvent`、`DatePickerStateNew`、`DatePickerStateSetDisabledMatcher`、`DatePickerStateSetDate`、`DatePickerStateSetDateFormat`、`DatePickerStateSetYearRange`、`DatePickerStateSetTimePrecision` |
| `description_list` | `TextView`、`DescriptionList` |
| `dialog` | `DialogEntrance`、`SelectState`、`SearchableItem`、`SelectToggleOpen`、`Button`、`Dialog`、`Input`、`Select` |
| `diff` | `DiffAnnotation`、`DiffState`、`DiffDecoration`、`DiffGutterMarker`、`DiffMode`、`DiffInlineUnit`、`DiffLineRange`、`Button` |
| `dock` | `DockSkin`、`DockArea` |
| `dropdown_button` | `PopupMenu`、`PopupMenuStateFor`、`Button`、`DropdownButton` |
| `editor` | `HighlightStatusModified`、`HighlightStatusCreated`、`HighlightStatusDeleted`、`Tabs`、`Editor`、`GutterStyle` |
| `empty` | `EmptyHeader`、`Button`、`Link`、`Avatar`、`Input`、`Dialog` |
| `form` | `SearchableItem`、`SelectState`、`SelectToggleOpen`、`SearchableListSelectOnly`、`Separator`、`Select`、`Form`、`Input` |
| `grid_layout` | `ButtonGroupEvent`、`ButtonGroup`、`Button`、`Switch`、`grid_layout` |
| `group_box` | `Switch`、`GroupBox`、`Checkbox`、`Button`、`RadioGroup`、`Radio`、`TextView` |
| `hover_card` | `HoverCardOpen`、`HoverCard`、`Link`、`Avatar`、`ScrollableElement`、`Button`、`HoverCardAnchor` |
| `icon` | `Icon`、`Button`、`ButtonIcon`、`PopupMenuStateFor`、`DropdownMenu`、`PopupMenu` |
| `image` | （没用 component::，直接搭 gpui 元素） |
| `input` | `InputContentType`、`Input`、`NativeMenu`、`InputAlign`、`Button`、`ListDelegate`、`ListItem` |
| `input_completion` | `Input`、`ListItem`、`PopoverSurface` |
| `input_group` | `InputGroupAddonAlignment`、`InputGroupButton`、`InputGroupText`、`Field`、`Input`、`InputContentType`、`InputGroup`、`Textarea` |
| `input_tokens` | `InputToken`、`InputGroupButton`、`InputGroup`、`Textarea`、`InputGroupAddon`、`InputGroupAddonAlignment`、`ButtonVariant`、`Input` |
| `kbd` | `Keystroke`、`Kbd` |
| `label` | `Label`、`Input`、`Toggle`、`Button` |
| `layout_direction` | `Button`、`TabBar`、`Input`、`Switch`、`Slider`、`Checkbox` |
| `list` | `ListItem`、`List` |
| `live_region` | `Button`、`LiveRegion` |
| `marker` | `MarkerIcon`、`Icon`、`MarkerContent`、`Marker`、`MarkerLoadingStyle`、`MarkerVariant`、`MarkerAlignment`、`Button` |
| `menu` | `Keystroke`、`KbdFormatStr`、`PopupMenu`、`Icon`、`ContextMenu`、`DropdownMenu`、`Button` |
| `message` | `Avatar`、`Bubble`、`BubbleVariant`、`MessageAlignment`、`Message`、`MessageAvatar`、`MessageHeader`、`MessageContent` |
| `message_scroller` | `MessageScrollerState`、`MessageAlignment`、`Bubble`、`BubbleVariant`、`Marker`、`MarkerVariant`、`MarkerContent`、`Message` |
| `native_menu` | `NativeMenu`、`Icon`、`Button` |
| `notification` | `NotificationType`、`Button`、`TextView`、`NotificationListState`、`Notification`、`NotificationDelivery`、`NotificationSettings` |
| `number_input` | `NumberInput`、`Button` |
| `otp_input` | `OtpInput` |
| `pagination` | `Pagination` |
| `popover` | `NotificationListState`、`Notification`、`ListItem`、`Keystroke`、`KbdFormatStr`、`Button`、`Separator`、`Popover` |
| `progress` | `Progress`、`ProgressCircle` |
| `questionnaire` | `Questionnaire`、`QuestionnaireActions`、`QuestionnaireChoice`、`QuestionnaireChoiceDescription`、`QuestionnaireChoices`、`QuestionnaireDescription`、`QuestionnaireError`、`QuestionnaireInput` |
| `radio` | `RadioGroup`、`Radio` |
| `rating` | `Rating` |
| `resizable` | `ResizableState`、`Resizable`、`Button` |
| `scrollbar` | `PopupMenu`、`DropdownMenu`、`Button` |
| `select` | `SearchableItem`、`SelectState`、`SelectToggleOpen`、`SelectClear`、`Select`、`SearchableListSelectOnly`、`Separator`、`Input` |
| `separator` | `Separator` |
| `settings` | `SearchableItem`、`GroupBoxVariant`、`SearchableListState`、`Button`、`SearchableListSelectOnly`、`Settings`、`Switch`、`Markdown` |
| `sheet` | `ListItem`、`Button`、`AlertDialog`、`Input`、`SheetPlacement`、`DatePicker`、`List`、`Sheet` |
| `shell` | `Button` |
| `shimmer` | `ShimmerStyle`、`ShimmerText`、`ShimmerSpread`、`Button`、`Marker`、`MarkerLoadingStyle`、`MarkerContent`、`Attachment` |
| `sidebar` | `SidebarCollapsible`、`DropdownMenu`、`PopupMenu`、`SidebarMenu`、`SidebarMenuItem`、`Switch`、`Badge`、`Sidebar` |
| `skeleton` | `Skeleton` |
| `slider` | `ClipboardEvent`、`Slider`、`Clipboard` |
| `speech` | `SpeechSink`、`RecognitionSession`、`SpeechError`、`AudioSink`、`AudioFormat`、`AudioCapture`、`SpeechState`、`SpeechEvent` |
| `spinner` | `Spinner` |
| `status_bar` | `StatusBar`、`Button`、`Separator`、`ProgressCircle` |
| `stepper` | `Stepper`、`StepperItem` |
| `story` | `Input`、`TitleBar`、`NotificationListState`、`AlertDialog`、`TextView`、`PopupMenu`、`DropdownMenu`、`Button` |
| `switch` | `Switch`、`Separator` |
| `table` | `Tag`、`TableCellEl`、`TableHead`、`TableCell`、`Table`、`TableHeader`、`TableRow`、`TableGroup` |
| `tabs` | `TabVariant`、`TabBar`、`Button`、`Tab` |
| `tag` | `Tag` |
| `textarea` | `Textarea`、`Button`、`AttachmentGroup`、`Attachment`、`AttachmentMedia`、`Icon`、`AttachmentContent`、`AttachmentTitle` |
| `theme_colors` | `SelectState`、`SearchableItem`、`SelectToggleOpen`、`SearchableListSelectOnly`、`Select`、`Button`、`Input`、`Scrollable` |
| `time_field` | `TimeField` |
| `toggle` | `ToggleGroupEvent`、`Toggle`、`ToggleGroup` |
| `toolbar` | `SearchableItem`、`SelectState`、`ComboboxState`、`Button`、`Toggle`、`Separator`、`SearchableListSelectOnly`、`Toolbar` |
| `tooltip` | `Button`、`Checkbox`、`Radio`、`Switch`、`Clipboard` |
| `tree` | `PopupMenu`、`Button`、`Tree`、`Label` |
| `virtual_list` | `ScrollAxis`、`VirtualList` |
| `welcome` | `TextView` |


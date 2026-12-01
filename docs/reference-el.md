# 元素与控件参考（按 Tailwind 思路组织）

这份移植的核心可以概括成两句话：

1. **gpui 只有少数几种元素（`ElKind`）**，但每种元素上有大量属性函数——就是 Tailwind 的“原子类”，只是写成了 C++ 的链式方法；
2. **kit 是控件层**，每个控件是“构造 + 一串属性函数 + `IntoEl()`”，属性函数最终翻译成上面那套元素 + 样式。

| 维度 | 数量 | 出处 |
| --- | --- | --- |
| 元素种类（`ElKind`） | **6** | `src/gpui/gpui.h` |
| `Style` 字段 | **130** | `src/gpui/gpui.h` |
| 元素属性函数 | **308** | `El`/`Div`/`Text` 上的链式方法 |
| kit 控件 | **66** | `src/ui/*.h` |
| 控件属性函数 | **931** | 各控件头文件 |

## 1. 元素种类（ElKind）

元素只有这几种，全部由工厂函数构造，落在当前帧 arena 里：

| kind | 工厂 | 用途 |
| --- | --- | --- |
| `Div` | `Div(cx->a)` | 盒子：布局、背景、边框、阴影、事件、滚动 |
| `Text` | `TextEl(cx->a, Str)` | 文本：字号/字重/颜色/换行/下划线 |
| `Canvas` | `CanvasEl(cx->a, paint, data)` | 画布：回调里自己调用 Canvas*/Path* 画 |
| `Progress` | `ProgressEl(...)` | 进度条（值 0..100） |
| `Icon` | `IconEl(...)` / `component::Icon` | 图标（字节码图标集） |
| `Image` | `ImageEl(a, src, alt)` | 位图或 SVG 图片 |

## 2. Style 字段（全部属性的底层）

`Style` 是 POD，共 **130** 个字段；链式属性函数往里写，布局时翻译成 taffy 的 `Style`。字段名：

```
shadows、tooltip、width、height、widthFrac、minW、minH、maxW、maxH、maxWFrac、aspect、flexGrow、flexShrink、flexBasis、flexBasisFrac、pad、margin、gapX、gapY、border、borderT、borderB、borderL、borderR、radius、corners、bg、borderColor、color、shadowCount、rotate、opacity、fontSize、lineHeight、dashOn、dashOff、anchorGap、anchorMargin、positionerTrigger、positionerPoint、absTop、absLeftRel、absTopRel、hoverBg、hoverFg、activeBg、groupHoverBg、focusId、tabIndex、keyContext、trapId、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、1、fontWeight、display、dir、align、alignSelf、justify、overflowY、overflowX、marginAuto、zIndex、focusLineColor、deferredLayer、anchor、positionerPlacement、positionerAlign、tabStop、focusOnPress、1、2、2、2、tooltipPlacement、alignContent、1、1、1、1、gridColumns、gridRows、gridColumnStart、gridColumnEnd、gridRowStart、gridRowEnd、relLengths、heightFrac、textBg、underlineThickness、1、1、1、2、1、1、fontFamily、fontFallbacks、tooltipShowDelayMs
```

## 3. 元素属性函数（按 Tailwind 分类）

| 分类 | 数量 |
| --- | --- |
| 布局 / Flex / Grid | 66 |
| 尺寸 | 26 |
| 间距 | 22 |
| 排版 | 23 |
| 颜色 | 6 |
| 边框 / 圆角 | 11 |
| 效果 | 11 |
| 交互 / 事件 | 48 |
| 滚动 / 裁剪 | 9 |
| 身份 / 无障碍 / 其他 | 86 |

### 布局 / Flex / Grid（66 个）

```
Flex()、FlexRow()、FlexCol()、FlexRowReverse()、FlexRowDir()、FlexColReverse()、FlexWrap()、Grid()、GridCols()、GridColsMinContent()、GridColsMaxContent()、GridRows()、GridRowsMinContent()、GridRowsMaxContent()、ColStart()、ColStartAuto()、ColEnd()、ColEndAuto()、RowStart()、RowStartAuto()、RowEnd()、RowEndAuto()、ColSpan()、ColSpanFull()、RowSpan()、RowSpanFull()、Grow()、Shrink0()、Flex1()、Flex1Rel()、FlexAuto()、FlexNone()、Basis()、BasisFrac()、Shrink()、ItemsCenter()、ItemsStart()、ItemsEnd()、ItemsStretch()、SelfStart()、SelfEnd()、SelfCenter()、JustifyBetween()、JustifyAround()、JustifyCenter()、JustifyEnd()、JustifyStart()、JustifyFlexStart()、JustifyFlexEnd()、BlockPluginSelection()、Wrap()、OverflowHidden()、Absolute()、Fixed()、ZIndex()、Top()、Left()、Bottom()、Right()、InsetS()、InsetE()、Inset0()、LeftRel()、RightRel()、TopRel()、BottomRel()
```

### 尺寸（26 个）

```
W()、WFrac()、HideScrollbar()、HideScrollbarX()、HideScrollbarY()、WithLoading()、WithFallback()、WithImageCache()、WithPlotAppearScope()、H()、SizeFull()、MinH()、MinW()、MaxW()、MaxWFrac()、Aspect()、MaxH()、Hover()、Washes()、Whitespaces()、Highlights()、Weight()、WhitespaceNormal()、WhitespaceNowrap()、HoverBg()、HoverFg()
```

### 间距（22 个）

```
Gap()、GapX()、GapY()、Pad()、PadX()、PadY()、PadL()、PadR()、PadS()、PadE()、PadT()、PadB()、Margin()、MarginX()、MarginY()、MarginL()、MarginR()、MarginS()、MarginE()、MarginT()、MarginB()、MlAuto()
```

### 排版（23 个）

```
Font()、LineHeight()、TextAlignment()、FontFeatures()、TextLeft()、TextCenter()、TextRight()、TextStart()、TextEnd()、Truncate()、LineClamp()、Underlines()、Bold()、Semibold()、Mono()、FontFamily()、FontFamilyId()、FontFallbacks()、Underline()、Strikethrough()、Italic()、TextEllipsis()、LineClampLines()
```

### 颜色（6 个）

```
Opacity()、Bg()、Fg()、CaretOut()、Caret()、SelectionOwner()
```

### 边框 / 圆角（11 个）

```
Border()、BorderT()、BorderB()、BorderL()、BorderR()、BorderS()、BorderE()、Radius()、RadiusS()、RadiusE()、Dashed()
```

### 效果（11 个）

```
Rotate()、Grayscale()、Shadows()、Shadow2xs()、ShadowXs()、ShadowSm()、ShadowMd()、ShadowLg()、ShadowXl()、Shadow2xl()、Refine()
```

### 交互 / 事件（48 个）

```
Click()、OnAccessibilityDefault()、OnAccessibilityIncrement()、OnAccessibilityDecrement()、OnClick()、OnScroll()、OnHover()、OnMouseMove()、OnMouseDown()、OnLongPress()、OnMouseUp()、OnMousePressure()、OnDragMove()、OnDrag()、OnMouseDownOut()、OnMouseUpOut()、OnDrop()、Active()、Focus()、FocusVisible()、FocusBorder()、FocusVisibleBorder()、DragOver()、Cursor()、ActiveBg()、FocusOnPress()、Group()、GroupHover()、GroupActive()、GroupHoverVisible()、GroupHoverBg()、GroupHoverBorder()、FocusId()、TrackFocus()、KeyContext()、OnAction()、OnClickAction()、OnClickActionAt()、OnKeyDown()、OnKeyUp()、OnModifiersChanged()、OnScrollWheel()、OnPinch()、OnGesture()、OnTouch()、TabStop()、FocusRing()、FocusLineStyle()
```

### 滚动 / 裁剪（9 个）

```
ScrollMask()、ClipY()、ScrollY()、ScrollX()、ClipX()、ScrollMode()、ScrollPlacement()、ScrollId()、ScrollFromPath()
```

### 身份 / 无障碍 / 其他（86 个）

```
ObjectFitMode()、ContentNormal()、ContentStart()、ContentEnd()、ContentCenter()、ContentStretch()、ContentBetween()、ContentAround()、ContentEvenly()、Corners()、PaintOffset()、Role()、AccessibilityId()、AriaLabel()、AriaLive()、AccessibilityDocument()、AriaDescription()、AriaValue()、AriaPlaceholder()、AriaDisabled()、AriaToggled()、AriaSelected()、AriaExpanded()、AriaActiveDescendant()、AriaNumericValue()、AriaMinNumericValue()、AriaMaxNumericValue()、AriaNumericValueStep()、AriaOrientation()、AriaPositionInSet()、AriaSizeOfSet()、AriaRowCount()、AriaColumnCount()、AriaRowIndex()、AriaColumnIndex()、AriaLevel()、PathId()、PathClick()、PathFocus()、StopMouseDown()、StopClick()、AuxiliaryClick()、SuppressTextSelection()、KeepTextSelection()、BoundsOut()、ReportLineSpan()、CustomCursor()、BindSlider()、BindSliderBounds()、BindInput()、BindInputText()、SelRange()、ExtraSelRanges()、ExtraCarets()、RangeOut()、Fades()、IndentGuides()、Spans()、MarkRange()、Child()、Medium()、Selectable()、GlyphSelection()、SelSrc()、SelMap()、DashArray()、Deferred()、DeferredLayer()、AnchorBelow()、AnchorFlip()、AnchorAbove()、AnchorCenterX()、AnchorMargin()、AnchorCorner()、CaptureKeyDown()、TabIndex()、TabGroup()、Debug()、DebugBelow()、TrapId()、Tip()、TipPlacement()、TipShowDelay()、Id()、SvgEl()、ImageEl()
```

## 4. 属性函数 ↔ Tailwind 对照

| gpui | Tailwind |
| --- | --- |
| `->FlexRow()/->FlexCol()` | `flex flex-row` / `flex flex-col` |
| `->Flex1()` | `flex-1`（grow 1 + shrink 1 + basis 0） |
| `->Grow(f)` | `grow-[f]` |
| `->ItemsCenter()` | `items-center` |
| `->JustifyCenter()` | `justify-center` |
| `->Gap(px)` / `->GapX` / `->GapY` | `gap-*` |
| `->Pad(px)` / `PadX` / `PadY` | `p-*` / `px-*` / `py-*` |
| `->W(px)` / `->H(px)` / `->WFull()` / `->SizeFull()` | `w-*` / `h-*` / `w-full` / `size-full` |
| `->MinW/MaxW/MinH/MaxH` | `min-w-*` / `max-w-*` … |
| `->Bg(Background{...})` | `bg-*`（纯色或渐变） |
| `->Fg(Rgba)` | `text-*` |
| `->Border(w, c)` / `Radius(r)` | `border` + `border-*` / `rounded-*` |
| `->Dashed()` | `border-dashed` |
| `->Shadows(&arr, n)` | `shadow-*` |
| `->Clip()` | `overflow-hidden` |
| `->ScrollY(off)` / `ScrollX(off)` | `overflow-y-auto`（偏移由状态给） |
| `->Font(px)` / `LineHeight(m)` | `text-*` / `leading-*` |
| `->TextCenter()` / `TextRight()` | `text-center` / `text-right` |
| `->HoverBg()` / `ActiveBg()` / `HoverFg()` | `hover:bg-*` / `active:bg-*` / `hover:text-*` |
| `->Cursor(kind)` | `cursor-*` |
| `->Absolute()` / `->Top(x)` … | `absolute` / `top-*` … |
| `->GridCols(...)` / `GridRows(...)` | `grid-cols-*` / `grid-rows-*` |
| `->Refine(Style{...}, field)` | 任意 class 的局部覆盖 |

## 5. 控件与它们的属性函数

共 **66** 个控件，属性函数合计 **931** 个。下表一行一个控件：构造签名 + 属性函数名。

| 控件 | 构造 | 属性函数（数量） |
| --- | --- | --- |
| `accordion` | `Accordion::New(Ctx* cx, Str id)` | `Title`、`Icon`、`Open`、`Disabled`、`Child`、`TitleStyle`、`ContentStyle`、`WithSize`、`Multiple`、`Bordered`、`Item`、`OnToggle`（12） |
| `alert` | `Alert::New(Ctx* cx, Str id, Str message)` | `Info`、`Success`、`Warning`、`Error`、`Title`、`Icon`、`Markdown`、`Content`、`Banner`、`Visible`、`OnClose`、`WithSize`（12） |
| `attachment` | `AttachmentMedia::New(Ctx* cx)` | `Src`、`Overlay`、`Child`、`WithSize`、`Refine`、`Layout`、`Status`、`WithShimmerStyle`、`Title`、`Description`、`LayoutForAxis`、`OnClick` …(+12)（24） |
| `avatar` | `Avatar::New(Ctx* cx)` | `Name`、`Src`、`Initials`、`Bg`、`Size`、`WithSize`、`Radius`、`Border`、`Placeholder`、`Child`、`Limit`、`Ellipsis`（12） |
| `badge` | `Badge::New(Ctx* cx)` | `Count`、`Max`、`Dot`、`Icon`、`Color`、`WithSize`、`Child`（7） |
| `breadcrumb` | `Breadcrumb::New(Ctx* cx)` | `Disabled`、`OnClick`、`Child`（3） |
| `bubble` | `Bubble::New(Ctx* cx)` | `Side`、`Alignment`、`Action`、`Child`、`WithVariant`、`Content`、`Reactions`、`Refine`（8） |
| `button` | `Button::New(Ctx* cx, Str id)` | `LoadingIcon`、`Loading`、`WithSize`、`Size`、`WithVariant`、`Primary`、`Secondary`、`Danger`、`Warning`、`Success`、`Info`、`Ghost` …(+51)（63） |
| `carousel` | `Carousel::New(Ctx* cx, Str id, Entity<CarouselState> state)` | `AccessibilityLabel`、`FocusRing`、`Child`、`Refine`、`TrackStyle`、`WithSize`（6） |
| `chart` | `PieChart::New(Ctx* cx, const char* file = __builtin_FILE(), int line = __builtin_LINE())` | `ChartEl`、`ChartOf`、`Slice`、`Label`、`OuterRadius`、`InnerRadius`、`InnerRadiusRatio`、`PadAngle`、`LabelGap`、`LabelColor`、`TooltipName`、`TooltipValue` …(+51)（63） |
| `checkbox` | `Self::New(Ctx* cx, Str id) { Self* self = ArenaNew<Self>(cx->a)` | `ChoiceRow`、`Indeterminate`、`Child`、`W`、`Role`、`ChoiceMark`、`ChoiceLabelColumn`（7） |
| `collapsible` | `Collapsible::New(Ctx* cx)` | `W`、`Gap`、`Open`、`MotionId`、`Trigger`、`Child`、`Content`（7） |
| `color_picker` | `ColorPicker::New(Ctx* cx, Str id)` | `Label`、`AccessibilityLabel`、`Icon`、`WithSize`、`FeaturedColors`、`OnChange`、`Refine`、`Placeholder`（8） |
| `combobox` | `Combobox::New(Ctx* cx, Str id, Entity<SearchableListState> state, InputState* query)` | `Multiple`、`Searchable`、`SearchPlaceholder`、`RenderTrigger`、`RenderFooter`、`RenderEmpty`、`Refine`、`Refiner`、`MaxSelected`、`OnQueryFocus`（10） |
| `command` | `Command::New(Ctx* cx, Str id, Entity<CommandState> state)` | `Entries`、`Items`、`Searchable`、`Filterable`、`HighlightMatches`、`Placeholder`、`Empty`、`Header`、`Footer`、`MaxH`、`Bordered`、`ScrollBounce` …(+6)（18） |
| `data_table` | — | （0） |
| `description_list` | `DescriptionList::New(Ctx* cx)` | `Horizontal`、`Vertical`、`Item`、`ItemEl`、`Child`、`Separator`、`Columns`、`LabelWidth`、`Bordered`、`Layout`、`WithSize`（11） |
| `dialog` | `Dialog::New(Ctx* cx)` | `OkText`、`OkVariant`、`CancelText`、`CancelVariant`、`ShowCancel`、`OnOk`、`OnCancel`、`OnClose`、`Child`、`Trigger`、`Title`、`Description` …(+27)（39） |
| `diff` | `Diff::New(Ctx* cx, Entity<DiffState> state)` | `DiffDecorationAt`、`DiffGutterMarkerAt`、`Unchanged`、`Excerpts`、`ParseConflicts`、`WithLanguage`、`WithMode`、`WithContextLines`、`WithExpansionLines`、`WithMinCollapsedLines`、`WithInlineUnit`、`WithInlineMaxLineLength` …(+33)（45） |
| `dock` | `DragPanelPreview::New(Ctx* cx, const PanelView* panel)` | `Of`、`DockInvalidPanelRender`、`WithSkin`（3） |
| `empty` | `EmptyHeader::New(Ctx* cx)` | `WithVariant`、`Media`、`Title`、`Description`、`Refine`、`Header`、`Content`（7） |
| `form` | `Form::New(Ctx* cx)` | `Child`、`Field`、`FieldEl`、`Required`、`Description`、`DescriptionEl`、`SpanAll`、`Visible`、`LabelIndent`、`Align`、`LabelLayout`、`Horizontal` …(+7)（19） |
| `group_box` | `GroupBox::New(Ctx* cx)` | `Id`、`Title`、`Child`、`Footer`、`WithVariant`、`Normal`、`Fill`、`Outline`、`Filled`、`Refine`、`TitleStyle`、`ContentStyle` …(+6)（18） |
| `hover_card` | `HoverCard::New(Ctx* cx)` | `Trigger`、`Content`、`ContentBuilder`、`Open`、`OpenDelay`、`CloseDelay`、`OnOpenChange`、`Anchor`、`TriggerStyle`（9） |
| `icon` | `Icon::New(Ctx* cx, IconName name)` | `View`、`Empty`、`Path`、`Data`、`Size`、`Color`、`Transform`、`Rotate`（8） |
| `input` | `Input::New(Ctx* cx, Str id, InputState* state)` | `DefaultContextMenu`、`Label`、`List`、`WithSize`、`Align`、`Disabled`、`Readonly`、`ContentType`、`Role`、`AccessibilityId`、`AriaLabel`、`Cleanable` …(+57)（69） |
| `kbd` | `Kbd::New(Ctx* cx, Str stroke)` | `Label`、`ForAction`、`ForActionAtFocus`、`Appearance`、`Outline`（5） |
| `label` | `Label::New(Ctx* cx, Str text, const char* file = __builtin_FILE(), int line = __builtin_LINE(), int column = GPUI_CALLER_COLUMN())` | `HighlightedLabel`、`Id`、`Secondary`、`Masked`、`Semibold`、`Font`、`Highlights`、`TextCenter`、`TextRight`、`LineHeight`（10） |
| `link` | `Link::New(Ctx* cx, Str id)` | `Href`、`Text`、`Disabled`、`OnOpen`、`Child`（5） |
| `list` | `List::New(Ctx* cx, Str id, Entity<ListState> state)` | `ListLoadingView`、`Selected`、`SecondarySelected`、`Confirmed`、`CheckIcon`、`Disabled`、`Style`、`AccessibilityLabel`、`ListSeparatorItem`、`WithDelegate`、`Sections`、`Count` …(+12)（24） |
| `menu` | `PopupMenu::New(Ctx* cx, Str id)` | `Menu`、`MenuWithCheck`、`MenuWithKbd`、`MenuWithAction`、`Action`、`OnClick`、`Link`、`Separator`、`Label`、`Element`、`Submenu`、`Disabled` …(+17)（29） |
| `message` | — | `MessageGroupColumn`、`MessageMetaRow`、`WithBubble`、`Aligned`、`Role`、`Alignment`、`WithStackStyle`、`Avatar`、`AvatarSlot`、`Header`、`Content`、`Footer`（12） |
| `message_scroller` | `MessageScroller::New(Ctx* cx, Str id, Entity<MessageScrollerState> state, MessageScrollerRowFn renderer, void* user)` | `H`、`Scrollbar`、`JumpButton`、`WithJumpButtonLabel`、`WithContentStyle`、`WithListStyle`、`WithRowStyle`、`WithJumpButtonStyle`、`WithJumpButtonRenderer`、`WithJumpButtonTransition`、`WithBottomFade`、`Refine`（12） |
| `native_menu` | `NativeMenu::New(Ctx* cx)` | `Menu`、`MenuWithCheck`、`MenuWithIcon`、`Separator`、`Submenu`、`OnSelect`、`NativeMenuFallbackOf`、`NativeMenuFallbackRow`、`NativeMenuFallbackOverlay`（9） |
| `notification` | `NotificationList::New(Ctx* cx, Entity<NotificationListState> state)` | `NotificationSystemFind`（1） |
| `pagination` | `Pagination::New(Ctx* cx, int64_t page, int64_t total)` | `Id`、`CurrentPage`、`TotalPages`、`VisiblePages`、`Compact`、`Disabled`、`WithSize`、`OnChange`（8） |
| `popover` | `Popover::New(Ctx* cx, Str id)` | `PopoverSurface`、`DropdownOpen`、`DropdownPlaceContent`、`Trigger`、`Content`、`ContentBuilder`、`Appearance`、`RefineWith`、`Open`、`DefaultOpen`、`Button`、`Anchor` …(+6)（18） |
| `progress` | `Progress::New(Ctx* cx)` | `Value`、`W`、`H`、`Loading`、`Id`、`AccessibilityLabel`、`WithSize`、`Size`、`Color`、`Label`（10） |
| `questionnaire` | `Questionnaire::New(Ctx* cx, Entity<QuestionnaireState> state)` | `WithSize`、`Child`、`Refine`、`IndicatorStyle`、`ContentStyle`、`ShortcutStyle`、`RenderIndicator`、`RenderShortcut`（8） |
| `radio` | `RadioGroup::New(Ctx* cx, Str id)` | `Child`、`Vertical`、`Horizontal`、`Selected`、`Disabled`、`WithSize`、`OnClick`、`OnChange`（8） |
| `rating` | `Rating::New(Ctx* cx, Str id)` | `Value`、`Max`、`Disabled`、`Color`、`WithSize`、`OnClick`（6） |
| `resizable` | — | `RenderResizeHandle`、`RenderResizeHandleWith`（2） |
| `scroll` | `Scrollable::New(Ctx* cx)` | `Id`、`Child`、`ScrollY`、`ScrollX`、`Axis`、`Placement`、`Mode`、`H`、`OnScroll`、`ScrollBounce`、`Scrollbar`、`VerticalScrollbar` …(+4)（16） |
| `searchable_list` | `SearchableList::New(Ctx* cx, Str id, Entity<SearchableListState> st, InputState* query)` | `Item`、`Items`、`Push`、`Checked`、`CheckIcon`、`Disabled`、`Selected`、`WithSize`、`Child`、`Refine`、`SearchableListPlaceMenu`、`OnQueryFocus` …(+5)（17） |
| `select` | `Select::New(Ctx* cx, Str id, Entity<SearchableListState> state)` | `AccessibilityLabel`、`TitlePrefix`、`Empty`、`Searchable`、`ScrollBounce`、`Multiple`、`OnMouseDownOut`、`TriggerBoundsOut`、`TriggerRefine`、`TriggerRefiner`（10） |
| `separator` | — | `Vertical`、`Horizontal`、`Dashed`、`Label`、`Color`（5） |
| `setting` | `SettingSection::New(Ctx* cx, Str heading)` | `Page`、`Pages`、`Section`、`EndSection`、`GroupFooter`、`GroupVariant`、`Item`、`ElementItem`、`DescriptionEl`、`FieldElement`、`SwitchField`、`CheckboxField` …(+16)（28） |
| `sheet` | — | `Title`、`Placement`、`Size`、`Resizable`、`Overlay`、`OverlayClosable`、`Open`、`Body`、`Footer`、`Scroll`、`OnClose`（11） |
| `shimmer` | `ShimmerText::New(Ctx* cx, Str text)` | `Id`、`WithShimmerStyle`、`Duration`、`HighlightColor`、`Spread`、`Reverse`、`Once`、`Fg`（8） |
| `sidebar` | `Sidebar::New(Ctx* cx, Str id)` | `Icon`、`Refine`、`LabelStyle`、`AccessibilityLabel`、`Active`、`Disabled`、`DefaultOpen`、`ClickToOpen`、`ClickToToggle`、`Suffix`、`Child`、`OnClick` …(+7)（19） |
| `skeleton` | `Skeleton::New(Ctx* cx)` | `Secondary`、`W`、`H`（3） |
| `slider` | `Slider::New(Ctx* cx, Str id, SliderState* state)` | `Reverse`、`Vertical`、`WithAxis`、`Disabled`、`TabStop`、`TabIndex`、`W`、`WFill`、`Bg`、`AccessibilityLabel`、`OnChange`（11） |
| `speech` | `SpeechButton::New(Ctx* cx, Entity<SpeechState> state)` | `Locale`、`ExpectedPhrases`、`Recognizer`、`Input`、`SystemFallback`、`StopTimeout`、`ShowWhenUnsupported`、`WithSize`、`Disabled`、`Refine`、`Liquid`（11） |
| `spinner` | `Spinner::New(Ctx* cx)` | `Speed`、`Ease`、`Id`、`WithSize`、`Size`、`Icon`、`IconData`、`Color`（8） |
| `status_bar` | `StatusBar::New(Ctx* cx)` | `Left`、`Center`、`Right`（3） |
| `stepper` | `Stepper::New(Ctx* cx, Str id)` | `Icon`、`Child`、`Disabled`、`Item`、`SelectedIndex`、`Layout`、`Vertical`、`TextCenter`、`ItemsCenter`、`WithSize`、`W`、`OnClick`（12） |
| `switch` | `Switch::New(Ctx* cx, Str id)` | `Label`、`AccessibilityLabel`、`Checked`、`Disabled`、`WithSize`、`Color`、`Tooltip`、`TooltipShowDelay`、`FocusRing`、`TabIndex`、`TabStop`、`OnClick` …(+1)（13） |
| `tab` | `Tab::New(Ctx* cx)` | `Label`、`AriaLabel`、`Icon`、`Prefix`、`Suffix`、`Child`、`Disabled`、`Selected`、`OnClick`、`WithVariant`、`Outline`、`Pill` …(+17)（29） |
| `table` | `Table::New(Ctx* cx, Str id)` | `Columns`、`Delegate`、`Rows`、`Stripe`、`Bordered`、`FocusRing`、`AccessibilityLabel`、`FixedColsBorder`、`ScrollbarVisible`、`ScrollbarMode`、`ScrollBounce`、`WithSize` …(+22)（34） |
| `tag` | `Tag::New(Ctx* cx, Str text)` | `Primary`、`Secondary`、`Danger`、`Success`、`Warning`、`Info`、`Outline`、`WithSize`、`Radius`、`Child`（10） |
| `title_bar` | `TitleBar::New(Ctx* cx)` | `Child`、`OnCloseWindow`（2） |
| `toolbar` | `Toolbar::New(Ctx* cx, Str id)` | `Label`、`Gap`、`Content`、`WithSize`、`Disabled`、`Contents`（6） |
| `tooltip` | `Tooltip::New(Ctx* cx, Str text)` | `MaxW`（1） |
| `touch_selection` | `EditMenu::New(Ctx* cx, Str id, Bounds anchor)` | `Item`、`Snapshot`、`WindowTouchSelectionOverlay`（3） |
| `tree` | `Tree::New(Ctx* cx, Str id, Entity<TreeState> state)` | `H`、`Icons`、`ScrollBounce`、`ContextMenu`（4） |
| `virtual_list` | `VirtualList::New(Ctx* cx, int count)` | `Id`、`RowH`、`ViewH`、`ScrollY`、`ScrollX`、`Sizes`、`MeasureRows`、`Handle`、`Scroll`、`Axis`、`Pad`、`Row`（12） |

## 6. 怎么用这两张表

- 写界面时：先想“用哪个元素/控件”，在第 5 节查控件的属性函数，在第 3 节查元素的属性函数；
- 不知道某个 Tailwind class 对应什么：查第 4 节；
- 某个属性没有对应函数：`->Refine(Style{.字段 = 值}, StyleField字段)` 直接改字段；
- 新增控件时：属性函数翻译成第 3 节的元素函数，不新增 `ElKind`。

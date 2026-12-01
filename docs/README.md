# 文档索引

这个目录是学习/查阅用的文档，按“先框架、再控件、再看源码文档”的顺序排。

## 一、框架设计

| 文档 | 内容 |
|---|---|
| [design-gpui.md](design-gpui.md) | **gpui 层**：分层与依赖、构建系统（amalgam 是什么、为什么）、基础设施（base.h、El 树、Style、taffy 布局、scene/绘制、Entity/Ctx、窗口与主循环）、怎么写程序、27 个 `examples/gpui/` 示例逐个讲解、调试工具 |
| [design-kit.md](design-kit.md) | **kit 层**：主题与 token、`component::Init`、builder 模式、受控组件、Deferred 浮层、图表、虚拟列表、story 画廊、kit 示例逐个讲解、两层的分界标准 |

## 二、元素与控件的“表面”

| 文档 | 内容 |
|---|---|
| [reference-el.md](reference-el.md) | 按 Tailwind 思路统计并列出：6 种 `ElKind`、130 个 `Style` 字段、308 个元素属性函数（按布局/尺寸/间距/排版/颜色/边框/效果/交互/滚动分组）、属性 ↔ Tailwind class 对照、66 个控件的属性函数总表 |
| [design-kit-components.md](design-kit-components.md) | **每个控件一页**：功能说明（中文）、Rust 模块原文档、构造签名、**属性函数表**（名字/参数/源码注释）、枚举/外观、真实用法片段、源码位置。共 66 个控件、1032 个属性函数 |

## 三、官方文档（镜像）

| 文档 | 内容 |
|---|---|
| [official-kit-components.md](official-kit-components.md) | gpui-kit.com 官方中文组件文档的本地副本（80 页合并，18157 行）。查“这控件干什么、有哪些变体、API 怎么用”看这里 |
| [official/](official/) | 同一份文档按控件拆成 80 个文件（`accordion.md`、`button.md`…），方便单个查阅 |

> 官方文档正文与图示由 GPUI Kit 以 CC BY 4.0 授权，这里只做了 HTML→Markdown 转换，
> 保留署名；代码示例适用 Apache-2.0。来源：https://gpui-kit.com/zh-CN/component/ （v0.12.0）。

## 四、清单与对照

| 文档 | 内容 |
|---|---|
| [gpui-examples.md](gpui-examples.md) | `examples/gpui/` 里 27 个从 zed 移植的示例清单：每个示例演示什么、对应哪个能力 |
| [rust-gpui-examples.md](rust-gpui-examples.md) | zed 原版 `crates/gpui/examples` 的对照表（哪些移植了、哪些没有、为什么） |

## 三份文档的分工（重要）

```
design-gpui.md          gpui 怎么用（元素、布局、绘制、状态）
design-kit.md           kit 怎么用（主题、组件模式、图表、列表）
design-kit-components.md  某控件在 C++ 里叫什么、有哪些函数（签名级）
official/              某控件是干什么的、有哪些变体（行为级，中文）
reference-el.md         全局统计：多少元素、多少属性函数、多少控件
```

学习的推荐顺序：`design-gpui.md` 第 4 节 → 跑 `gpui/hello_world` → `design-gpui.md` 第 6 节 →
`design-kit.md` 第 5 节 → 跑 `story` → 用 `official/` + `design-kit-components.md` 查具体控件。

## 重新生成

| 脚本 | 作用 |
|---|---|
| `D:\mmgame\gen_components2.py` | 重新生成 `design-kit-components.md`（扫 `src/ui/*.h` 与 Rust 源码） |
| `D:\mmgame\gen_reference.py` | 重新生成 `reference-el.md`（扫 `gpui.h` 的 `ElKind`/`Style`/方法） |
| `D:\mmgame\scrape_kit_docs.py` | 重新抓取 `official/`（80 页） |

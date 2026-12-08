# 自定义卡片及更多

> 构建卡片、卡片功能、徽章、视图、仪表盘策略和面板，让用户加载到自己的 Home Assistant 中，而无需更改前端。

Source: https://www.hasscn.top/contributors/frontend/custom-ui/

内置卡片涵盖了很多内容，但并非全部。你可以在不触碰[前端仓库](https://github.com/home-assistant/frontend)的情况下，向界面添加自己的构建块：编写一个 JavaScript 文件，将其加载到 Home Assistant 中，然后像使用内置卡片一样使用它。数以千计的社区卡片就是这样制作出来的。

## 你可以构建什么

| 内容 | 显示位置 | 页面 |
| --- | --- | --- |
| [卡片](https://www.hasscn.top/contributors/glossary/card/) | 在仪表盘上，与内置卡片并列 | [自定义卡片](https://www.hasscn.top/contributors/frontend/custom-ui/card/) |
| [卡片功能](https://www.hasscn.top/contributors/glossary/card-feature/) | 在磁贴卡片或其他支持功能的卡片内 | [自定义卡片功能](https://www.hasscn.top/contributors/frontend/custom-ui/card-feature/) |
| [徽章](https://www.hasscn.top/contributors/glossary/badge/) | 在视图的顶部 | [自定义徽章](https://www.hasscn.top/contributors/frontend/custom-ui/badge/) |
| [策略](https://www.hasscn.top/contributors/glossary/strategy/) | 通过代码生成整个仪表盘、一个视图或一个分区 | [自定义策略](https://www.hasscn.top/contributors/frontend/custom-ui/strategy/) |
| [视图](https://www.hasscn.top/contributors/glossary/view/)布局 | 以你自己的方式排列视图中的卡片 | [自定义视图](https://www.hasscn.top/contributors/frontend/custom-ui/view/) |
| [面板](https://www.hasscn.top/contributors/glossary/panel/) | 一个独立的完整页面，在侧边栏中有链接 | [自定义面板](https://www.hasscn.top/contributors/frontend/custom-ui/panel/) |

## 工作原理

它们中的每一个都是[自定义元素](https://developer.mozilla.org/docs/Web/API/Web_components/Using_custom_elements)：一个以标签名注册的 JavaScript 类。Home Assistant 会创建该元素，在其上设置属性，例如 `hass` 和配置，并将其放到页面上。元素渲染什么内容由你决定。

1. **编写元素**，将其放在一个 JavaScript 模块中，并使用 `customElements.define()` 注册它。
2. **加载模块**到 Home Assistant 中，作为[仪表盘资源](https://www.hasscn.top/contributors/frontend/custom-ui/resources/)。面板则通过它们自己的配置来加载。
3. **使用它**，在仪表盘中加上 `custom:` 前缀，例如 `type: custom:my-card`。

为了方便查找，你还可以注册你的元素，使其显示在卡片选择器、功能选择器或新建仪表盘对话框中，并为其选项提供可视化编辑器。

## 使用哪些工具

你可以使用任何能生成标准自定义元素的库，也可以完全不用库。这些页面上的示例使用纯 JavaScript，因此你可以直接复制它们并看到效果，无需构建步骤。

对于更大型的项目，[Lit](https://lit.dev/) 是一个不错的选择：前端本身就在使用它，因此[架构](https://www.hasscn.top/contributors/frontend/architecture/)页面上的模式可以沿用。将你自己的 Lit 副本或任何其他库打包进你的模块中。

前端没有面向自定义卡片的公共组件库。前端仓库中没有任何内容将 `ha-*` 元素列为受支持的，也没有承诺它们保持不变。它们只在需要时由前端加载，并且可能在任何版本中发生变化。如果你的卡片依赖于其中之一，它可能会毫无预警地失效。

`ha-card` 在实践中是唯一的例外，但这并非书面承诺。它是内置卡片的容器，接受卡片主题变量，例如 `--ha-card-background` 和 `--ha-card-border-radius`，大多数自定义卡片会将内容包裹在其中，正如[自定义卡片示例](https://www.hasscn.top/contributors/frontend/custom-ui/card/)所做的那样。使用它可以让你的卡片融入其中，但要知道它与其他元素一样没有承诺保障。对于其他任何内容，例如选择器或表单字段，请自行构建或打包。要在卡片中显示内置卡片或某个标准对话框，请使用[卡片辅助工具](https://www.hasscn.top/contributors/frontend/custom-ui/card/#card-helpers)，前端会特意为自定义卡片加载它们。

## 共享概念

- **`hass`**：包含 Home Assistant 完整状态的对象。每次变更时，你的元素都会获得一个新对象。[hass 对象参考](https://www.hasscn.top/contributors/frontend/reference/hass-object/)列出了其中的内容。
- **`setConfig(config)`**：以你的卡片、徽章或功能的 YAML 配置调用。当配置无效时抛出错误，Home Assistant 会将其显示给用户。
- **`custom:` 前缀**：将你的元素与内置元素区分开来。你的元素 `my-card` 以 `type: custom:my-card` 的形式使用。

## 设计

当自定义卡片与内置卡片风格一致时，看起来效果最佳。使用[主题变量](https://www.hasscn.top/contributors/frontend/architecture/theming/)，例如 `--card-background-color` 和 `--primary-text-color`，让你的卡片遵循用户的主题和深色模式。设计领域的[仪表盘](https://www.hasscn.top/contributors/design/dashboards/)页面解释了内置卡片的设计方式及其原因。还要确保它能配合键盘和屏幕阅读器使用：参见[使其可访问](https://www.hasscn.top/contributors/frontend/custom-ui/card/#make-it-accessible)。

## 分享它

卡片、卡片功能、徽章、策略和视图布局都以仪表盘插件的形式发布在市场中，一个文件可以包含其中多个。参见[仪表盘卡片和插件](https://www.hasscn.top/contributors/marketplace/guides/dashboard/)。如果想让人先在网页上试用你的卡片，参见[实时演示](https://www.hasscn.top/contributors/frontend/custom-ui/demo/)。

面板则不同：市场没有针对它们的类型。参见[分享面板](https://www.hasscn.top/contributors/frontend/custom-ui/panel/#share-a-panel)。

认为你的卡片应该成为前端本身的一部分？项目建议你首先在[市场](https://www.hasscn.top/contributors/marketplace/)中发布新卡片。你可以积累经验，并且可以更快地迭代。一旦它成熟并拥有了用户群，请联系维护者，例如在 [Discord](https://www.home-assistant.io/join-chat/) 的 [**#frontend**](https://discord.com/channels/330944238910963714/1475552784278360176) 频道中，看看它是否应该作为内置功能发布。

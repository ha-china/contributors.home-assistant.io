# 自定义视图

> 编写你自己的视图布局，以内置视图无法做到的方式排列仪表盘视图中的卡片。

Source: https://www.hasscn.top/contributors/frontend/custom-ui/view/

一个[视图（view）](https://www.hasscn.top/contributors/glossary/view/)决定其卡片的排列方式。内置视图类型包括 sections、masonry、sidebar 和 panel。自定义视图类型允许你编写自己的布局，例如自由形式的画布或固定网格。

Home Assistant 仍会创建卡片和徽章，并使它们保持最新。你的视图只负责放置它们。

> [!NOTE]
> 想通过代码生成视图的卡片？那是[视图策略](https://www.hasscn.top/contributors/frontend/custom-ui/strategy/#a-view-strategy)，而不是自定义视图。

## 示例

```js
class MyNewView extends HTMLElement {
  setConfig(config) {
    this._config = config;
  }

  set cards(cards) {
    this._cards = cards;
    this._render();
  }

  _render() {
    this.style.display = "grid";
    this.style.gridTemplateColumns = "repeat(auto-fill, minmax(300px, 1fr))";
    this.style.gap = "8px";
    this.replaceChildren(...this._cards);
  }
}

customElements.define("my-new-view", MyNewView);
```

将其作为[资源](https://www.hasscn.top/contributors/frontend/custom-ui/resources/)加载，并将其设置为视图的类型：

```yaml
views:
  - title: Home
    type: custom:my-new-view
    cards:
      - type: tile
        entity: light.living_room
```

视图编辑器只提供内置视图类型，也没有类似 `window.customCards` 的列表可供添加你的视图类型。因此，人们会在 YAML 中设置自定义视图类型：通过视图编辑器菜单中的 **在 YAML 中编辑**，或通过仪表盘的 **原始配置编辑器**。请在 README 中说明这一点。

## 视图会获得什么

| 属性 | 说明 |
| --- | --- |
| `setConfig(config)` | 视图的配置。 |
| `hass` | Home Assistant 的完整状态。 |
| `lovelace` | 仪表盘：其配置、是否处于编辑模式，以及用于保存它的函数。 |
| `narrow` | 在窄屏幕上为 `true`。 |
| `path` | 视图在仪表盘配置中的位置，例如 `["views", 0]`。 |
| `cards` | 卡片元素，已准备好放置。 |
| `badges` | 徽章元素。 |

[masonry 视图](https://github.com/home-assistant/frontend/blob/dev/src/panels/lovelace/views/hui-masonry-view.ts)是视图元素的内置示例。

## 为每张卡片存储布局数据

如果你的视图需要记住每张卡片的某些信息，例如位置或大小，请将其存储在卡片的 `view_layout` 选项中。Home Assistant 会将其与卡片配置一起保留，否则会忽略它：

```yaml
- type: tile
  entity: light.living_room
  view_layout:
    column: 2
    row: 1
```

## 编辑、删除和添加卡片

在编辑模式下，你的视图可以通过触发事件来打开仪表盘编辑器的对话框。每个事件都包含卡片在仪表盘配置中的 `path`：你的视图的 `path`，后面跟着 `"cards"` 和卡片的索引。

| 事件 | 详情 | 作用 |
| --- | --- | --- |
| `ll-create-card` | `{ path: [...path, "cards"] }` | 卡片选择器，用于向视图添加卡片。 |
| `ll-edit-card` | `{ path: [...path, "cards", index] }` | 卡片的编辑器。 |
| `ll-delete-card` | `{ path: [...path, "cards", index], silent: false }` | 删除卡片。使用 `silent: false` 时，随后会显示带有撤销按钮的消息。 |

触发这些事件，使其冒泡并跨越 shadow root：

```js
this.dispatchEvent(
  new CustomEvent("ll-edit-card", {
    detail: { path: [...this.path, "cards", 3] },
    bubbles: true,
    composed: true,
  })
);
```

较旧的视图只发送数字路径，例如 `[0, 3]` 表示第一个视图的第四张卡片。目前这仍然有效。

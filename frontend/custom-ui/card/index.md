# 自定义卡片

> 构建你自己的仪表盘卡片。包括元素、其配置、在分区视图和瀑布流视图中的尺寸，以及前端提供的辅助工具。

Source: https://www.hasscn.top/contributors/frontend/custom-ui/card/

Last verified on 2026-12-03, against https://github.com/home-assistant/frontend/blob/dev/src/panels/lovelace/custom-card-helpers.ts.

自定义卡片是一个自定义元素，Home Assistant 会像放置内置卡片一样将它放到仪表盘上。它会获得自己的配置和 Home Assistant 的状态，并渲染你想要的任何内容。

## 第一张卡片

在你的配置文件夹中创建 `www/state-card-example.js`：

```js
class StateCardExample extends HTMLElement {
  // Called with the YAML configuration of the card. Throw an
  // error and Home Assistant shows it instead of the card.
  setConfig(config) {
    if (!config.entity) {
      throw new Error("You need to define an entity");
    }
    this._config = config;
    this._render();
  }

  // Called with a new hass object on every change in the home.
  set hass(hass) {
    this._hass = hass;
    this._render();
  }

  _render() {
    if (!this._config || !this._hass) {
      return;
    }

    const stateObj = this._hass.states[this._config.entity];
    const state = stateObj
      ? this._hass.formatEntityState(stateObj)
      : "not found";

    if (!this._content) {
      this.innerHTML = `<ha-card><div class="content"></div></ha-card>`;
      this._content = this.querySelector(".content");
      this._content.style.padding = "16px";
    }
    this._content.textContent = `${this._config.entity} is ${state}`;
  }

  // Height in the masonry view, in units of 50 pixels.
  getCardSize() {
    return 1;
  }

  // Size in the grid of the sections view.
  getGridOptions() {
    return { columns: 6, rows: 1, min_rows: 1 };
  }
}

customElements.define("state-card-example", StateCardExample);
```

使用 URL `/local/state-card-example.js` 和类型 **JavaScript 模块** 将其注册为资源。然后以 YAML 格式将其添加到仪表盘：

```yaml
type: custom:state-card-example
entity: light.living_room
```

你注册的标签名 `state-card-example` 会成为类型 `custom:state-card-example`。

`ha-card` 是内置卡片用于背景、边框和阴影的元素。使用它，你的卡片就会看起来和其他卡片一样，并遵循主题。像每个 `ha-*` 元素一样，它并不是有保证的 API，请参阅[使用哪些工具](https://www.hasscn.top/contributors/frontend/custom-ui/#which-tools-to-use)。

## 卡片 API

| 成员 | 是否必需 | 作用 |
| --- | --- | --- |
| `setConfig(config)` | 是 | 接收配置。调用不频繁：在卡片创建时，以及配置发生变化时。配置无效时抛出 `Error`。 |
| `hass` | | 每当 Home Assistant 的状态发生变化时，都会设置一个新的 `hass` 对象。这很频繁。只更新发生变化的内容。 |
| `getCardSize()` | | 卡片在瀑布流视图（masonry view）中的高度，为一个数字或一个返回数字的 promise。1 表示 50 像素。默认为 1。 |
| `getGridOptions()` | | 卡片在分区视图（sections view）中的尺寸。 |
| `preview` | | 当卡片显示在卡片编辑器中时，设置为 `true`。 |

`hass` 对象在 [hass 对象参考](https://www.hasscn.top/contributors/frontend/reference/hass-object/) 中描述。它的格式化器，例如 `hass.formatEntityState()` 和 `hass.formatEntityName()`，会按照用户的语言和单位将状态和名称转换为文本。请使用它们，而不是显示原始状态。

## 在分区视图中的尺寸

一个分区是一个 12 列的网格。每行高 56 像素，行与行之间间隔 8 像素。`getGridOptions()` 告诉网格你的卡片默认有多大，以及用户可以将其调整到什么程度：

| 选项 | 默认值 | 含义 |
| --- | --- | --- |
| `columns` | `12` | 列数，或使用 `"full"` 表示全宽。 |
| `rows` | `"auto"` | 行数。使用 `"auto"` 时，卡片高度与其内容相同，并且无法调整高度。 |
| `min_columns`, `max_columns` | | 宽度的限制。 |
| `min_rows`, `max_rows` | | 高度的限制。 |

如果没有 `getGridOptions()`，卡片会占据分区的全宽，其高度随内容而定。

`columns` 请使用 3 的倍数，例如 3、6、9 或 12。这些值会与其他卡片对齐。`rows: 2` 的卡片高 120 像素：两行 56 像素加上一个 8 像素的间隙。

```js
getGridOptions() {
  return { columns: 6, rows: 2, min_rows: 2 };
}
```

## 在瀑布流视图中的尺寸

瀑布流视图将卡片放置在列中，并使用 `getCardSize()` 将它们均匀分布。当你向另一个元素询问其尺寸时，请等到它被定义后再询问，因为卡片是延迟加载的：

```js
await customElements.whenDefined(element.localName);
return element.getCardSize();
```

## 只获取你需要的数据

`hass` 会在家中的每次状态变化时改变，即使你的卡片显示的内容没有任何变化。卡片可以通过请求 [上下文（context）](https://www.hasscn.top/contributors/frontend/architecture/hass-and-contexts/) 来只获取部分数据。当卡片被添加到页面时，触发一个 `context-request` 事件：

```js
connectedCallback() {
  const event = new CustomEvent("context-request", {
    bubbles: true,
    composed: true,
  });
  event.context = "states";
  event.subscribe = true;
  event.callback = (states, unsubscribe) => {
    this._unsubscribe = unsubscribe;
    this._states = states;
    this._render();
  };
  this.dispatchEvent(event);
}

disconnectedCallback() {
  this._unsubscribe?.();
  this._unsubscribe = undefined;
}
```

回调会获得上下文的值，并且在设置了 `subscribe` 后，每次变化时都会再次调用。卡片被移除时务必取消订阅。上下文的键，例如 `states`、`entities`、`hassApi` 和 `hassInternationalization`，定义在 [`src/data/context/index.ts`](https://github.com/home-assistant/frontend/blob/dev/src/data/context/index.ts)。

## 卡片辅助工具

前端为自定义卡片提供了几个辅助工具，例如在你的卡片内创建内置卡片：

```js
const helpers = await window.loadCardHelpers();
const card = helpers.createCardElement({
  type: "tile",
  entity: "light.living_room",
});
card.hass = this._hass;
```

`loadCardHelpers()` 在仪表盘面板加载后可用。它返回：

- `createCardElement`、`createBadgeElement`、`createRowElement`、`createHeaderFooterElement` 和 `createHuiElement`，用于创建内置元素。以这种方式创建的元素需要设置 `hass`，就像你的元素一样。
- `showAlertDialog`、`showConfirmationDialog`、`showPromptDialog` 和 `showEnterCodeDialog`，用于打开标准对话框。
- `importMoreInfoControl`，用于加载更多信息对话框的控件。
- `computeCssColor` 和 `computeCssVariableName`，用于按内置卡片的方式将主题颜色名称转换为 CSS。`computeCssColor("red")` 返回 `var(--red-color)`，`computeCssVariableName("red")` 返回 `--red-color`。不是主题颜色名称的值，例如 `#ff0000`，会原样返回。
- `subscribeVisibility`，用于遵循[可见性条件](https://www.hasscn.top/contributors/frontend/custom-ui/card/#follow-visibility-conditions)。

较新的辅助工具在旧版本的 Home Assistant 中不存在。颜色辅助工具从 Home Assistant 2026.12 开始提供，而 `subscribeVisibility` 还要更新。使用辅助工具前请检查它是否存在，并在它不存在时仍能正常工作。

### 遵循可见性条件

会显示或隐藏自身部分的卡片，例如列表的行，可以使用与卡片编辑器中 **可见性** 选项卡相同的条件。`subscribeVisibility(hass, conditions, onChange, context)` 会评估这些条件，并在结果每次变化时以 `"visible"`、`"hidden"` 或 `"unknown"` 调用 `onChange`。在 Home Assistant 给出回答之前，它会报告 `"unknown"`。

它返回一个包含两个函数的对象。每次有新的 `hass` 时调用 `update(hass)`，以便重新检查由浏览器自行检查的条件。卡片被移除时调用 `unsubscribe()`。

仅当卡片已在页面上并且有了第一个 `hass` 后再订阅，这个 `hass` 通常在 `connectedCallback()` 之后到达。辅助工具是异步加载的，因此请在它们加载完成后再次检查，以防卡片在此期间已被移除：

```js
connectedCallback() {
  this._subscribeVisibility();
}

set hass(hass) {
  this._hass = hass;
  if (this._visibility) {
    this._visibility.update(hass);
  } else {
    this._subscribeVisibility();
  }
  this._render();
}

disconnectedCallback() {
  this._visibility?.unsubscribe();
  this._visibility = undefined;
}

async _subscribeVisibility() {
  if (this._visibility || !this._hass || !this.isConnected) {
    return;
  }
  const helpers = await window.loadCardHelpers();
  if (this._visibility || !this.isConnected || !helpers.subscribeVisibility) {
    return;
  }
  this._visibility = helpers.subscribeVisibility(
    this._hass,
    [{ condition: "state", entity: "sun.sun", state: "above_horizon" }],
    (result) => {
      this._sunUp = result === "visible";
      this._render();
    }
  );
}
```

可选的 `context` 可以包含一个 `entity_id`，用于省略了实体的 `state` 和 `numeric_state` 条件。

## 确保可访问性

人们会使用屏幕阅读器、仅用键盘，或在开启大号文字的手机上使用仪表盘。设计（Design）区域中的[可访问性](https://www.hasscn.top/contributors/design/foundations/accessibility/)文档包含需要遵循的要求和前端模式。对于自定义卡片，大部分都可归结为以下几点：

- 为控件使用原生元素，例如 `<button>` 和 `<input>`。它们支持键盘操作，并会告诉屏幕阅读器它们是什么。带有 `click` 监听器的 `<div>` 则两者都做不到。
- 为每个控件提供可访问名称。带有可见文本的按钮本身就有名称。只有图标的按钮需要 `aria-label`。
- 保留可见的焦点环。当你更改控件的外观时，请为其提供 `:focus-visible` 样式，以替代你移除的样式。
- 在浅色和深色主题中检查每一组颜色的对比度。优先使用主题变量，以便你的卡片适应每个主题。

[卡片功能](https://www.hasscn.top/contributors/frontend/custom-ui/card-feature/)、徽章以及你卡片的编辑器也是如此。

前端中的内置卡片都做到了这些，因此它们是最好的参考示例。在 [`src/panels/lovelace/cards/`](https://github.com/home-assistant/frontend/tree/dev/src/panels/lovelace/cards) 中查看一个与你相近的卡片，并在 [`src/panels/lovelace/card-features/`](https://github.com/home-assistant/frontend/tree/dev/src/panels/lovelace/card-features) 中查看它的功能，了解它们如何命名控件以及处理焦点。

## 后续步骤

- 添加可视化编辑器，并将你的卡片放入卡片选择器：[卡片编辑器和选择器](https://www.hasscn.top/contributors/frontend/custom-ui/card-editor/)。
- 为磁贴卡片添加快捷控件：[自定义卡片功能](https://www.hasscn.top/contributors/frontend/custom-ui/card-feature/)。

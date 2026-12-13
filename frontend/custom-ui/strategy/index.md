# 自定义策略

> 用代码生成整个仪表盘、视图或分区，并在仪表盘编辑器中提供它。

Source: https://www.hasscn.top/contributors/frontend/custom-ui/strategy/

[策略（strategy）](https://www.hasscn.top/contributors/glossary/strategy/)是一段生成仪表盘配置的代码。仪表盘不再是一列卡片，而是声明“使用这个策略”，策略会在每次仪表盘加载时根据家中的内容生成卡片。Home Assistant 为你构建的 **概览** 仪表盘、区域仪表盘、地图和能源仪表盘都是策略。

共有三种类型：

- **仪表盘策略（dashboard strategy）** 生成整个仪表盘及其所有视图。
- **视图策略（view strategy）** 生成一个视图。
- **分区策略（section strategy）** 在分区视图中生成一个分区。

它们协同工作。仪表盘策略通常会生成一个视图列表，每个视图都使用一个视图策略，这样每个视图只在有人打开时才构建。

## 策略的工作方式

策略是一个带有静态 `generate()` 方法的自定义元素（custom element）。它接收策略配置和 `hass`，并返回它所生成内容的配置：仪表盘、视图或分区。

标签名决定了类型：`ll-strategy-dashboard-<name>`、`ll-strategy-view-<name>` 或 `ll-strategy-section-<name>`。`<name>` 就是配置中 `custom:` 后面的内容。`strategy` 部分中的所有内容，包括你自己的选项，都会作为 `config` 传递给 `generate()`。

像自定义卡片一样，将你的策略作为[资源（resource）](https://www.hasscn.top/contributors/frontend/custom-ui/resources/)加载。

[内置策略](https://github.com/home-assistant/frontend/tree/dev/src/panels/lovelace/strategies)是很好的示例。[地图仪表盘策略](https://github.com/home-assistant/frontend/blob/dev/src/panels/lovelace/strategies/map/map-dashboard-strategy.ts)是一个比较小的例子。

## 仪表盘策略

仪表盘策略返回整个仪表盘的配置：

```js
class MyDemoDashboardStrategy extends HTMLElement {
  static async generate(config, hass) {
    const name = hass.config.location_name || "Home Assistant";

    return {
      title: config.title || "My demo dashboard",
      views: [
        {
          title: "Home",
          path: "home",
          cards: [
            { type: "markdown", content: `# Welcome to ${name}` },
            { type: "entities", entities: ["sun.sun"] },
          ],
        },
      ],
    };
  }
}

customElements.define(
  "ll-strategy-dashboard-my-demo",
  MyDemoDashboardStrategy
);
```

将其用作仪表盘的配置：

```yaml
strategy:
  type: custom:my-demo
  title: Generated dashboard
```

[注册它](https://www.hasscn.top/contributors/frontend/custom-ui/strategy/#register-your-strategy)并指定 `strategyType: "dashboard"`，用户就可以在添加仪表盘的对话框中的 **社区仪表盘** 下选择它。

### 建议标题和图标

仪表盘策略可以通过静态方法 `getCreateSuggestions(hass)` 为新仪表盘建议标题和图标。用户在创建之前仍然可以修改这两者。

```js
static getCreateSuggestions(hass) {
  return { title: "My demo dashboard", icon: "mdi:view-dashboard" };
}
```

## 视图策略

视图策略返回一个视图的配置。可以在任何仪表盘的视图中使用它：

```yaml
views:
  - strategy:
      type: custom:my-area
      area: living_room
```

下面的视图策略显示一个区域（area）的实体（entity）。它上面的仪表盘策略为每个区域创建一个使用该视图策略的视图。`hass.areas`、`hass.devices` 和 `hass.entities` 中保存着注册表（registry），因此两者都不需要获取任何数据。

```js
class MyAreaDashboardStrategy extends HTMLElement {
  static async generate(config, hass) {
    return {
      title: config.title || "Areas",
      views: Object.values(hass.areas).map((area) => ({
        title: area.name,
        path: area.area_id,
        strategy: { type: "custom:my-area", area: area.area_id },
      })),
    };
  }
}

class MyAreaViewStrategy extends HTMLElement {
  static async generate(config, hass) {
    const areaId = config.area;
    const areaDevices = new Set(
      Object.values(hass.devices)
        .filter((device) => device.area_id === areaId)
        .map((device) => device.id)
    );

    const cards = Object.values(hass.entities)
      .filter(
        (entity) =>
          entity.area_id === areaId ||
          (!entity.area_id && areaDevices.has(entity.device_id))
      )
      .map((entity) => ({ type: "tile", entity: entity.entity_id }));

    return { cards: [{ type: "grid", cards }] };
  }
}

customElements.define(
  "ll-strategy-dashboard-my-area",
  MyAreaDashboardStrategy
);
customElements.define("ll-strategy-view-my-area", MyAreaViewStrategy);
```

两者都使用名称 `my-area`：一个作为仪表盘策略，一个作为视图策略。这没有问题，因为类型是标签名的一部分。

## 分区策略

分区策略返回一个分区及其卡片的配置。可以在分区视图中使用它，与常规分区并列：

```yaml
views:
  - type: sections
    sections:
      - strategy:
          type: custom:my-domain
          domain: light
```

下面的分区策略为某个域（domain）的每个已注册实体显示一个磁贴，例如所有的灯：

```js
class MyDomainSectionStrategy extends HTMLElement {
  static async generate(config, hass) {
    const cards = Object.keys(hass.entities)
      .filter((entityId) => entityId.startsWith(`${config.domain}.`))
      .map((entityId) => ({ type: "tile", entity: entityId }));

    return { type: "grid", cards };
  }
}

customElements.define(
  "ll-strategy-section-my-domain",
  MyDomainSectionStrategy
);
```

[注册它](https://www.hasscn.top/contributors/frontend/custom-ui/strategy/#register-your-strategy)并指定 `strategyType: "section"`，用户在创建分区并选择 **自动分区** 时，就可以在 **社区分区** 下选择它。选择之后，分区编辑器会打开并显示你的[设置](https://www.hasscn.top/contributors/frontend/custom-ui/strategy/#settings)。

### 显示预览

对话框将每个分区策略显示为带有实时预览的磁贴。要实现这一点，请添加一个静态方法 `getStubConfig(hass)`，它返回一个带有良好默认值的策略配置。它可以是异步的。对话框会将其传递给 `generate()` 来渲染预览，新分区将以它作为初始配置。

```js
static getStubConfig(hass) {
  return { type: "custom:my-domain", domain: "light" };
}
```

在 `type` 中包含 `custom:`，就像在配置中一样。如果没有 `getStubConfig()`，或者它抛出异常，磁贴将不显示预览。请选择在大多数家庭中都能显示一些内容的默认值。

## 注册你的策略

在 `window.customStrategies` 中注册你的策略，用户就可以在仪表盘编辑器中选择它，而无需编写任何 YAML：

```js
window.customStrategies = window.customStrategies || [];
window.customStrategies.push({
  type: "my-demo",
  strategyType: "dashboard",
  name: "My demo dashboard",
  description: "A starter dashboard generated from JavaScript.",
  documentationURL: "https://example.com/my-demo-dashboard",
});
```

| 键 | 是否必需 | 含义 |
| --- | --- | --- |
| `type` | 是 | 策略的名称，不含 `custom:`。 |
| `strategyType` | 是 | `"dashboard"` 或 `"section"`。 |
| `name` | | 对话框中显示的名称。 |
| `description` | | 名称下方的一段简短描述。 |
| `documentationURL` | | 指向你文档的链接。前端目前还不会在任何地方显示它。 |

视图策略目前还无法在编辑器中选择，因此无需注册它们。

对话框要看到资源，必须先加载该资源。添加或更新之后，请重新加载页面并再次打开对话框。

## 何时重新生成

策略在仪表盘加载时运行。默认情况下，当实体、设备、区域或楼层注册表发生变化时，它会再次运行，因此新设备无需重新加载即可显示。状态变化不会触发它。

要改变这一点，请添加一个静态属性 `registryDependencies`，其中包含你的策略所依赖的注册表：`entities`、`devices`、`areas`、`floors`、`labels` 和 `panels` 中的任意组合。对于永远不需要再次运行的策略，请使用空列表。若要完全控制，可以添加一个静态方法 `shouldRegenerate(config, oldHass, newHass)`，当策略应该再次运行时返回 `true`。

```js
class MyDemoDashboardStrategy extends HTMLElement {
  static registryDependencies = ["areas"];

  static async generate(config, hass) {
    // ...
  }
}
```

## 设置

策略可以有一个针对其选项的可视化编辑器。从静态方法 `getConfigElement()` 返回一个编辑器元素。它的工作方式类似于[卡片编辑器](https://www.hasscn.top/contributors/frontend/custom-ui/card-editor/#a-visual-editor-of-your-own)：Home Assistant 使用策略配置调用 `setConfig()` 并设置 `hass`，编辑器则携带新配置触发 `config-changed` 事件。

请为每个分区策略提供编辑器：这是用户在对话框中选择你的分区后首先看到的东西。如果没有编辑器，他们只能使用 YAML 编辑器。

```js
class MyDomainSectionStrategy extends HTMLElement {
  static getConfigElement() {
    return document.createElement("my-domain-strategy-editor");
  }

  static async generate(config, hass) {
    // ...
  }
}
```

仪表盘策略还有两个额外的静态选项：

- `configRequired = true`：该策略没有设置就无法工作。Home Assistant 会在创建仪表盘之前显示编辑器。
- `noEditor = true`：该策略没有可编辑的设置。

## 旧式命名

为旧版本 Home Assistant 编写的策略看起来有所不同。它们仍然可以加载，但请按照本页所述的方式编写新策略：

- 标签名 `ll-strategy-<name>`，不含类型。当没有元素以带类型的标签名（如 `ll-strategy-dashboard-<name>`）注册时，Home Assistant 会使用它。
- 使用 `generateDashboard({ config, hass })` 和 `generateView({ view, config, hass })` 而不是静态的 `generate()`。Home Assistant 只对没有 `generate()` 的策略调用它们。策略配置位于 `config.strategy` 和 `view.strategy` 中。分区策略没有旧式形式。
- 选项放在 `options` 键中。只包含 `type` 和 `options` 的策略配置在到达 `generate()` 时，选项会被上移到 `type` 旁边。

## 提示

- 保持 `generate()` 快速。它在每次加载时都会运行，仪表盘会等待它完成。
- `hass` 已经以简短形式包含了区域、设备和实体。对于它没有的数据，例如完整的实体注册表条目，请使用 `hass.callWS()`。在仪表盘策略中只执行一次，并通过配置将结果传递给你的视图策略。
- 策略可以使用任何卡片，包括你自己的自定义卡片。
- 为策略编写测试。它们是从数据到配置的纯函数，因此很容易测试。

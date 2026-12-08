# 卡片编辑器和选择器

> 为你的自定义卡片提供一个可视化编辑器、一个合理的默认配置，以及在卡片选择器及其推荐中的一席之地。

Source: https://www.hasscn.top/contributors/frontend/custom-ui/card-editor/

人们期望无需编写 YAML 就能添加和设置卡片。你的自定义卡片可以参与其中：它可以出现在卡片选择器中，以可用的配置启动，并拥有一个可视化编辑器。

## 显示在卡片选择器中

在你的模块中向 `window.customCards` 添加一个条目：

```js
window.customCards = window.customCards || [];
window.customCards.push({
  type: "state-card-example",
  name: "State card",
  description: "Shows the state of one entity.",
  preview: true,
  documentationURL: "https://example.com/state-card",
});
```

| 键 | 必填 | 含义 |
| --- | --- | --- |
| `type` | 是 | 你卡片的标签名，不含 `custom:`。 |
| `name` | | 选择器中显示的名称。 |
| `description` | | 名称下方的简短描述。 |
| `preview` | | 在选择器中显示卡片的实时预览。默认为 `false`。 |
| `documentationURL` | | 在卡片编辑器中添加一个帮助链接。 |
| `getEntitySuggestion` | | 为某个实体推荐你的卡片。见下文。 |

你的卡片会出现在选择器的社区卡片分区中。

没有用于图片或图标的键。设置 `preview: true` 后，选择器会显示你的卡片本身。不设置时，选择器显示 `description`。

为了显示预览，选择器会用 [`getStubConfig()`](https://www.hasscn.top/contributors/frontend/custom-ui/card-editor/#a-default-configuration) 返回的配置创建你的卡片，并在其上设置 `hass`。这发生在打开选择器的人的家庭环境中，因此只有当 `getStubConfig()` 返回的配置在任何家庭中都可用时，才设置 `preview`。如果 `setConfig()` 因此抛出错误，选择器会改为显示描述。用户无法与预览交互：选中它就会选中该卡片。

屏幕阅读器在选择器中会根据 `name` 朗读你的磁贴，没有名称时则根据 `type`。请为每个条目都提供 `name`。

## 默认配置

当有人选中你的卡片时，Home Assistant 会向静态方法 `getStubConfig()` 请求一个初始配置。返回时不要包含 `type`：

```js
static getStubConfig(hass, entities, entitiesFallback) {
  const light = entities.find((id) => id.startsWith("light."));
  return { entity: light ?? "sun.sun" };
}
```

`entities` 包含尚未添加到仪表盘的实体，`entitiesFallback` 包含已添加的实体。两者都会排除不可用或未知的实体，因此任一列表都可能为空：请保留一个回退项，例如示例中的 `sun.sun`。如果没有 `getStubConfig()`，卡片启动时只包含其类型。

## 为实体推荐你的卡片

当有人在卡片选择器中选中一个实体时，Home Assistant 会为该实体推荐卡片。你的卡片可以通过其 `window.customCards` 条目上的 `getEntitySuggestion`，加入这些推荐，位于内置推荐下方的社区卡片分区中：

```js
getEntitySuggestion: (hass, entityId) => {
  if (!entityId.startsWith("light.")) {
    return null;
  }
  return {
    config: { type: "custom:state-card-example", entity: entityId },
  };
},
```

当你的卡片不适用于该实体时返回 `null`，或返回一个推荐，或为多个变体返回一个列表。一个推荐包含：

- `config`（必填）：卡片的配置，包含带 `custom:` 的类型。
- `label`：变体的简短名称，显示在卡片名称之后。仅当返回多个推荐时才设置它。

只在合理的情况下推荐你的卡片。检查实体的域（domain）、设备类别（device class）或支持的功能。为每个实体都推荐的卡片会让所有人的选择器变得杂乱。

## 带表单的可视化编辑器

对大多数卡片来说，表单就足够了。从静态方法 `getConfigForm()` 返回一个 schema，Home Assistant 会用与内置卡片相同的控件渲染表单：

```js
static getConfigForm() {
  return {
    schema: [
      { name: "entity", required: true, selector: { entity: {} } },
      {
        type: "grid",
        name: "",
        schema: [
          {
            name: "name",
            selector: { entity_name: {} },
            context: { entity: "entity" },
          },
          {
            name: "icon",
            selector: { icon: {} },
            context: { icon_entity: "entity" },
          },
        ],
      },
      { name: "theme", selector: { theme: {} } },
    ],
    computeLabel: (schema) =>
      schema.name === "icon" ? "Special icon" : undefined,
    computeHelper: (schema) =>
      schema.name === "entity" ? "The entity to show" : undefined,
    assertConfig: (config) => {
      if (config.other_option) {
        throw new Error("'other_option' is not supported.");
      }
    },
  };
}
```

| 键 | 必填 | 含义 |
| --- | --- | --- |
| `schema` | 是 | 表单的字段。 |
| `computeLabel(schema, localize)` | | 返回字段的标签。返回 `undefined` 表示使用默认值：Home Assistant 知道 `entity` 等常见名称的标签。 |
| `computeHelper(schema, localize)` | | 返回更长的帮助文本，显示在字段下方。 |
| `assertConfig(config)` | | 每次变更时调用。抛出错误可关闭可视化编辑器，例如当用户编写的 YAML 表单无法显示时。错误消失后，可视化编辑器会重新可用。 |

### Schema 字段

一个字段有一个 `name`（配置中的键），通常还有一个 `selector`。[选择器（selector）](https://www.hasscn.top/contributors/glossary/selector/)与蓝图和自动化编辑器使用的是同一套，例如 `entity`、`number`、`boolean`、`select`、`icon` 和 `theme`。[选择器文档](https://www.home-assistant.io/docs/blueprint/selectors/)列出了全部选择器。字段的其他选项：

- `required`：字段必须有值。
- `default`：字段留空时的值。
- `context`：将字段与另一个字段关联。在示例中，图标选择器会显示在 `entity` 字段中所选实体的图标。
- `visible`：仅在条件满足时显示字段，例如 `{ field: "mode", value: "advanced" }`。

字段可以分组：

- `type: "grid"` 将其 `schema` 并排排列。设置 `column_min_width`（例如 `"200px"`）来控制何时换行。
- `type: "expandable"` 将其 `schema` 放在一个可展开和折叠的分区中，并带有一个 `title`。

两者都有 `name` 和一个 `flatten` 选项。设置 `flatten: true` 或 `name` 为空时，组的值会进入主配置。否则它们会进入以该名称为键的子对象。完整的选项集见 [`src/components/ha-form/types.ts`](https://github.com/home-assistant/frontend/blob/dev/src/components/ha-form/types.ts)。

### 实体名称

示例中的 `entity_name` 选择器让用户选择实体的命名方式：使用其自身名称、所属设备、区域或楼层，或使用自定义文本。它的值正是 `hass.formatEntityName()` 所接受的内容，因此可以直接传入：

```js
const name = this._hass.formatEntityName(stateObj, this._config.name);
```

该选择器本身有两个选项：

- `entity_id`：用于预览名称的固定实体，代替来自 `context.entity` 的实体。
- `default_name`：字段尚未配置值（`undefined`）时显示的值。它接受与值相同的形状：一个字符串、一个名称项或它们的列表。

关于它能做什么，请参阅 [hass 对象参考](https://www.hasscn.top/contributors/frontend/reference/hass-object/#formatentityname)。

## 自己的可视化编辑器

当表单不够用时，编写你自己的编辑器元素，并从静态方法 `getConfigElement()` 返回它：

```js
static getConfigElement() {
  return document.createElement("state-card-example-editor");
}
```

Home Assistant 会用配置在编辑器上调用 `setConfig()`，并在其上设置 `hass`，就像对待卡片一样。如果你的编辑器有 `lovelace` 属性，Home Assistant 也会设置它，其中包含有关仪表盘的信息。没有该属性的普通元素不会获得它。当用户更改了某些内容时，触发一个 `config-changed` 事件，并携带完整的新配置：

```js
class StateCardExampleEditor extends HTMLElement {
  setConfig(config) {
    this._config = config;
  }

  set hass(hass) {
    this._hass = hass;
  }

  _changed(newConfig) {
    this.dispatchEvent(
      new CustomEvent("config-changed", {
        detail: { config: newConfig },
        bubbles: true,
        composed: true,
      })
    );
  }
}

customElements.define(
  "state-card-example-editor",
  StateCardExampleEditor
);
```

当卡片同时具有两者时，会使用 `getConfigElement()`。

## 没有选项的卡片

当有人在选择器中选中一张卡片时，卡片编辑器会打开，即使该卡片没有任何可设置的内容。如果没有 `getConfigForm()` 或 `getConfigElement()`，编辑器只提供 YAML，并提示此类型的元素不支持可视化编辑器。**可见性** 标签页以及分区视图中的 **布局** 标签页都属于可视化编辑器，因此也不可用。

改为返回一个空表单。此时 **配置** 标签页为空，没有字段也没有提示信息，用户仍然可以在其他标签页中不写 YAML 地设置卡片的可见性和尺寸：

```js
static getConfigForm() {
  return { schema: [] };
}
```

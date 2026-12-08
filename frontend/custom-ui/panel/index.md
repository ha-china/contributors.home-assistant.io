# 自定义面板

> 在 Home Assistant 中添加你自己的完整页面，在侧边栏中有一个链接，并实时访问家中的状态。

Source: https://www.hasscn.top/contributors/frontend/custom-ui/panel/

[面板（panel）](https://www.hasscn.top/contributors/glossary/panel/)是 Home Assistant 中的一个完整页面，例如仪表盘、地图或设置。自定义面板就是你自己的页面：一个自定义元素（custom element），它和其他所有元素一样获得同一个 `hass` 对象，并在侧边栏旁边占满整个屏幕。集成使用它们来实现自己的界面，用户也可以在 YAML 中添加它们。

## 一个示例

在你的配置文件夹中创建 `www/example-panel.js`：

```js
class ExamplePanel extends HTMLElement {
  set hass(hass) {
    this._hass = hass;
    this._render();
  }

  set narrow(narrow) {
    this._narrow = narrow;
    this._render();
  }

  set panel(panel) {
    this._panel = panel;
    this._render();
  }

  _render() {
    if (!this._hass || !this._panel) {
      return;
    }
    const count = Object.keys(this._hass.states).length;
    this.innerHTML = `
      <p>There are ${count} entities.</p>
      <p>The screen is ${this._narrow ? "" : "not "}narrow.</p>
      <pre>${JSON.stringify(this._panel.config, null, 2)}</pre>
    `;
  }
}

customElements.define("example-panel", ExamplePanel);
```

然后在 `configuration.yaml` 中注册该面板，并重启 Home Assistant：

```yaml
panel_custom:
  - name: example-panel
    url_path: example
    sidebar_title: Example panel
    sidebar_icon: mdi:server
    module_url: /local/example-panel.js
    config:
      hello: world
```

该面板会在 `/example` 打开，并在侧边栏中有一个链接。

## 配置选项

| 选项 | 含义 |
| --- | --- |
| `name` | 你的元素的标签名。必填。 |
| `url_path` | 面板的 URL。默认为 `name`。必须唯一。 |
| `sidebar_title` | 侧边栏中的文本。没有它，面板不会出现在侧边栏中。 |
| `sidebar_icon` | 侧边栏中的图标。默认为 `mdi:bookmark`。 |
| `module_url` | 你的 JavaScript 模块的 URL。设置这一项、`js_url`，或两者都设置：如果都不设置，面板不会被注册。 |
| `js_url` | 经典 JavaScript 文件的 URL。当你同时设置两者时，前端的旧版构建使用这一项，而现代构建使用 `module_url`。 |
| `config` | 你想传递给面板的任何内容。它会以 `panel.config` 的形式出现，旁边还有 Home Assistant 添加的、包含面板设置的 `_panel_custom` 键。 |
| `require_admin` | 仅向管理员显示该面板。默认为 `false`。 |
| `embed_iframe` | 在 iframe 中渲染该面板，与前端其余部分隔离开。默认为 `false`。 |
| `trust_external_script` | 不经询问即从另一台主机加载脚本。默认为 `false`，此时会要求用户确认，因为该脚本会获得对 Home Assistant 的完全访问权限。 |
| `handle_safe_area` | 当你的面板自行处理手机屏幕的安全区域（例如刘海）时，设置为 `true`。这样 Home Assistant 就不会在面板周围添加自己的内边距。默认为 `false`。 |

集成会通过 `panel_custom` 集成中的 `async_register_panel()` 从 Python 注册自定义面板。它接受相同的选项，但有几个选项名称不同：`webcomponent_name` 对应 `name`，`frontend_url_path` 对应 `url_path`，`trust_external` 对应 `trust_external_script`。

## 面板会获得什么

Home Assistant 会在你的元素上设置这些属性：

| 属性 | 它是什么 |
| --- | --- |
| `hass` | Home Assistant 的完整状态。每次变更时都会重新设置。参见 [hass 对象参考](https://www.hasscn.top/contributors/frontend/reference/hass-object/)。 |
| `narrow` | 当面板应使用适用于窄屏幕的布局时为 `true`。 |
| `route` | 当前路由：`prefix` 是面板的 URL，`path` 是 URL 的其余部分。用它来处理面板内部的页面。 |
| `panel` | 面板信息。`config` 选项位于 `panel.config` 中，与 `_panel_custom` 键一起。 |

你的面板负责它的整个页面，包括页眉以及在窄屏幕上打开侧边栏的方式。

## 编写标准类

前端会在其现代构建和旧版构建中加载自定义面板。请使用标准 JavaScript 类来定义你的元素。不支持转译为 ES5 函数的元素。

## 分享面板

[Marketplace](https://www.hasscn.top/contributors/marketplace/) 无法单独安装面板。它了解四种类型：集成、仪表盘插件、主题和模板。仪表盘插件会作为[仪表盘资源（dashboard resource）](https://www.hasscn.top/contributors/frontend/custom-ui/resources/)加载，没有任何东西会将它注册为面板。

你可以通过两种方式分享面板：

- **作为文件。** 人们将你的 JavaScript 文件下载到他们的 `www` 文件夹，添加[示例](https://www.hasscn.top/contributors/frontend/custom-ui/panel/#an-example)中的 `panel_custom` YAML，然后重启 Home Assistant。他们需要手动更新它。
- **放在[自定义集成（custom integration）](https://www.hasscn.top/contributors/marketplace/guides/integrations/)中。** 该集成用自己的文件夹通过 `hass.http.async_register_static_paths()` 提供 JavaScript 文件，并用 `async_register_panel()` 注册面板。当集成卸载时，再用 `frontend` 集成中的 `async_remove_panel()` 将其移除。Marketplace 会将整个内容作为集成来安装和更新。内置的 [Dynalite 集成](https://github.com/home-assistant/core/blob/dev/homeassistant/components/dynalite/panel.py)就是以这种方式注册其面板的。

# 加载

> Home Assistant 如何表示某项操作正在进行中，从加载指示器到能报告操作结果的按钮。

Source: https://www.hasscn.top/contributors/design/patterns/loading/

你的家并不总是即时响应。设备需要一点时间才能应答，历史记录需要获取，备份需要几分钟。一次好的等待会告诉人们：事情正在发生，结果将会出现在哪里。

## 何时使用

当人们否则会盯着一个看起来卡住或空白的屏幕时，就显示加载状态。根据等待发生在哪里来选择指示器：

- **整个区域都在加载，而且你不知道需要多久**：使用[加载指示器（spinner）](https://www.hasscn.top/contributors/design/components/spinner/)。
- **按钮启动了一个就地执行的操作**：按钮显示自己正处于忙碌状态。
- **操作就地完成，没有别的地方可以展示结果**：使用[进度按钮](https://www.hasscn.top/contributors/design/components/progress-button/)。
- **内容加载到一个你已经熟悉的布局中**，比如表格的行或磁贴的文字：使用骨架屏，即一个与内容形状相同的灰色占位符。
- **一项操作有多个步骤**：展示各步骤的进度，让人们知道进行到哪一步了。

## 工作方式

### 加载指示器

加载指示器有四种尺寸：`tiny`（16 像素）、`small`（28）、`medium`（48，默认值）和 `large`（68）。

Live demo of `ha-spinner`.

```html
<ha-spinner size="tiny"></ha-spinner>
<ha-spinner size="small"></ha-spinner>
<ha-spinner size="medium"></ha-spinner>
<ha-spinner size="large"></ha-spinner>
```

### 忙碌按钮

带有 `loading` 的[按钮](https://www.hasscn.top/contributors/design/components/button/)会用加载指示器代替其标签，并且无法再次被选中，因此操作不会启动两次。前端的确认对话框在操作运行期间就是这样处理其主按钮的。

进度按钮更进一步。当操作完成后，它会在绿色按钮上显示一个对勾图标，或在红色按钮上显示一个警示图标，持续两秒。它只说明*失败了*，而不说明*为什么*。当人们需要知道原因时，还要显示一个[错误](https://www.hasscn.top/contributors/design/patterns/errors/)。

Live demo of `ha-button`, `ha-progress-button`.

```html
<ha-button loading>Save</ha-button>
<ha-progress-button progress>Restart</ha-progress-button>
```

### 骨架屏

骨架屏在内容加载期间保持布局不变，这样内容到达时不会发生跳动。前端提供 `ha-skeleton`，以及用于常见形状的 `ha-skeleton-text` 和 `ha-skeleton-icon`。数据表格、磁贴和设备仪表盘都使用它们。

默认情况下，一道柔和的光波会扫过页面上 `effect="sheen"` 的骨架屏。它是一道斜向的波，从内容中文字起始一侧的顶部角落延伸到相对的底部角落，每个骨架屏显示它自己那一段。它从一个骨架屏流入下一个，到达末尾后立即重新开始，而中途出现的骨架屏会加入其中，而不是从头开始。

当内容可以在数据到达之前自行绘制时，用 `ha-skeleton-overlay` 包裹它，而不是手工构建骨架屏。它会从内容本身读取骨架：每一行文字、图标、图像、绘图和卡片特性都会得到自己的一块，因此骨架屏与将要出现的内容相匹配。用 `data-skeleton` 标记其他也应作为一块的内容，例如另一个控件。

Live demo of `ha-skeleton-icon`, `ha-skeleton-text`. 数据表格的一行在加载时的样子：ha-skeleton-icon 和 ha-skeleton-text。

```html
<div style="display: flex; align-items: center; gap: 16px">
  <ha-skeleton-icon></ha-skeleton-icon>
  <ha-skeleton-text></ha-skeleton-text>
</div>
<div style="display: flex; align-items: center; gap: 16px">
  <ha-skeleton-icon></ha-skeleton-icon>
  <ha-skeleton-text style="--ha-skeleton-text-width: 200px"></ha-skeleton-text>
</div>
```

### 淡入

加载指示器是淡入的，而不是突然弹出，但并非都以相同的节奏出现：

- **骨架屏**会立即淡入，大约持续 300 毫秒。它代表内容本身，因此若再等待就会在布局应该出现的地方留下空白。
- **加载指示器或进度条**通常先等半秒再淡入。某些较慢的区域，比如备份和更新，会等满一秒。当加载在该时间内完成时，人们就永远不会看到指示器一闪而过。
- **内容本身**在到达时立即出现，没有自己的淡入。在 `ha-skeleton-overlay` 下，每一部分会在其骨架块让位时淡入，时长为 `--ha-animation-duration-fast`：默认 150 毫秒，在减少动态效果时则立即出现。

### 加载在哪里结束

加载状态总是终结于三种结果之一：内容、[空状态](https://www.hasscn.top/contributors/design/patterns/empty-states/)或[错误](https://www.hasscn.top/contributors/design/patterns/errors/)。请求失败时绝不要让加载指示器继续转下去，数据还在路上时也绝不要显示“这里什么都没有”。

仪表盘卡片遵循同样的规则。每张卡片都要处理加载、错误、不可用的实体以及不存在的实体。

## 无障碍

- 加载指示器具有进度条的角色，并带有翻译后的“正在加载”标签。给一组骨架屏赋予同样的角色和标签，而不是显示可见的“正在加载”文字。
- 骨架屏和加载指示器在没有动态效果时仍保留其含义。当人们要求减少动态效果时，光波会停止，内容出现时也没有淡入。参见[动态效果](https://www.hasscn.top/contributors/design/foundations/motion/)。
- 当加载以错误结束时，将其显示为人们可以阅读的文字，而不只是一个红色按钮。

## 组件

- [加载指示器](https://www.hasscn.top/contributors/design/components/spinner/)
- [按钮](https://www.hasscn.top/contributors/design/components/button/)和[进度按钮](https://www.hasscn.top/contributors/design/components/progress-button/)
- [提醒](https://www.hasscn.top/contributors/design/components/alert/)，在加载失败时使用

## 在代码中

```ts
html`
  <ha-spinner size="small"></ha-spinner>
  <ha-button .loading=${this._saving}>Save</ha-button>
  <ha-progress-button .progress=${this._running}>
    Restart
  </ha-progress-button>
`;
```

当进度按钮的操作完成时，对它调用 `actionSuccess()` 或 `actionError()`。骨架屏 `ha-skeleton`、`ha-skeleton-text` 和 `ha-skeleton-icon` 位于 [`src/components/skeleton/`](https://github.com/home-assistant/frontend/tree/dev/src/components/skeleton) 中。

将加载指示器包裹在 `ha-fade-in` 中（来自 [`src/components/animation/`](https://github.com/home-assistant/frontend/tree/dev/src/components/animation)）以使其淡入：

```ts
html`
  <ha-fade-in .duration=${300} easing="ease-in">
    <div role="progressbar" aria-label=${localize("ui.common.loading")}>
      <ha-skeleton-text></ha-skeleton-text>
    </div>
  </ha-fade-in>
  <ha-fade-in .delay=${500}><ha-spinner></ha-spinner></ha-fade-in>
`;
```

将数据到达之前就自行绘制的内容包裹在 `ha-skeleton-overlay` 中，它同样位于 [`src/components/skeleton/`](https://github.com/home-assistant/frontend/tree/dev/src/components/skeleton)。它会自己为骨架屏赋予进度条角色和翻译后的标签：

```ts
html`
  <ha-skeleton-overlay .loading=${this._loading}>
    <my-content></my-content>
  </ha-skeleton-overlay>
`;
```

- 用 `loading` 打开它，或者从内容内部触发 `skeleton-loading` 事件：`fireEvent(this, "skeleton-loading", { loading: true })`，完成后触发 `{ loading: false }`。最近的覆盖层会接收它。请使用 `fireEvent`，因为该事件必须冒泡并穿过影子根才能到达那里。
- 用 `data-skeleton="none"` 标记一个元素，使其被排除并保持显示；用 `keep` 使其保持显示但读取其内部内容；或用 `text`、`round` 或 `block` 将其绘制为该形状的一块。
- 将你自己的骨架屏放入 `skeleton` 插槽，以替代从内容读取的骨架屏。
- 当内容发生变化但尺寸不变时，调用 `refresh()`，以便重新读取骨架屏。

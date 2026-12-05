---
title: 添加状态卡片
description: 显示实体及其图标、名称和状态或控件的行，以及如何为某个集成域添加一个。
order: 2
---

状态卡片（state card）是针对单个实体的紧凑行：包含它的图标、名称、上次变更时间，以及它的状态，或者一个用于更改它的小控件。你可以在使用旧版设计的域的更多信息对话框顶部，以及示例库中找到它们。

大多数域并不需要自己的状态卡片。如果没有，实体在可以开关时会显示一个开关（toggle），否则以文本形式显示其状态。只有当某个域需要在该行中使用不同的控件（如数字输入框或下拉选择）时，才添加状态卡片。

状态卡片位于 [`src/state-summary/`](https://github.com/home-assistant/frontend/tree/dev/src/state-summary) 中，每个域对应一个元素。

## 为某个域添加状态卡片

此示例为一个名为 `example` 的域添加状态卡片。

1. Add `"example"` to `DOMAINS_WITH_CARD` in `src/common/const.ts`.
2. Create `src/state-summary/state-card-example.ts`, with an element called `state-card-example`. It gets `stateObj` and `inDialog`, which is `true` when the card is shown in the more-info dialog. Anything else it needs, like `localize`, the entity formatters, or `callService`, it reads from [contexts](/frontend/architecture/hass-and-contexts/).
3. Import it in `src/state-summary/state-card-content.ts`:

   ```ts
   import "./state-card-example";
   ```

`state-card-content` picks the element by domain: `state-card-<domain>` for the domains in the list, `state-card-toggle` for other entities that can be toggled, and `state-card-display` for the rest. An unavailable entity uses `state-card-display`. An entity with a `custom_ui_state_card` attribute skips all of this: the attribute names the element to use, and it gets the same `stateObj` and `inDialog`.

请参考现有的状态卡片，例如 `state-card-number.ts` 或 `state-card-select.ts`，了解其结构以及它们所共用的 `state-info` 元素。

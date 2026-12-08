# WebSocket API

> 前端使用的 API。连接如何工作、核心命令、错误处理，以及如何从集成添加你自己的命令。

Source: https://www.hasscn.top/contributors/core/internals/websocket-api/

Home Assistant 在 `/api/websocket` 提供 WebSocket API。它是主要 API：前端和配套应用几乎一切都使用它，并且它可以在变化发生时以流式传输。集成会向其中添加自己的命令，因此命令数量远超本页列出的内容。

对于 JavaScript，请使用 [home-assistant-js-websocket](https://github.com/home-assistant/home-assistant-js-websocket) 库。它处理身份验证、重新连接和订阅，并且前端使用的就是它。

## 连接如何工作

1. 客户端连接。服务器发送 `auth_required`。
2. 客户端发送带有访问令牌的 `auth` 消息。
3. 服务器回复 `auth_ok`，或者回复 `auth_invalid` 并关闭连接。
4. 命令阶段开始。客户端发送命令，服务器发送结果和订阅消息。
5. 任一方关闭连接。

每条消息都是一个带有 `type` 的 JSON 对象。在命令阶段，客户端发送的每条消息还带有一个 `id`：一个随每条命令递增的数字。服务器会把它发回的所有内容都带上该 `id`，因此你可以将答复与命令对应起来。

## 身份验证

连接后，服务器会立即发送：

```json
{
  "type": "auth_required",
  "ha_version": "2026.10.0"
}
```

发送访问令牌。有关如何获取访问令牌，请参阅[身份验证 API](https://www.hasscn.top/contributors/core/internals/auth-api/)。

```json
{
  "type": "auth",
  "access_token": "ABCDEFGH"
}
```

如果令牌有效：

```json
{
  "type": "auth_ok",
  "ha_version": "2026.10.0"
}
```

如果无效，你会收到带有 `message` 的 `auth_invalid`，并且服务器会断开连接。

## 启用功能

身份验证后，客户端可以立即使用 `supported_features` 开启可选功能。目前，唯一的功能是 `coalesce_messages`：随后服务器会将消息捆绑起来，以 JSON 列表的形式批量发送，而不是逐条发送。

```json
{
  "id": 1,
  "type": "supported_features",
  "features": {
    "coalesce_messages": 1
  }
}
```

## 结果和错误

服务器会为每条命令回复一个 `result`，但 `ping` 除外，它会得到 `pong`：

```json
{
  "id": 6,
  "type": "result",
  "success": true,
  "result": null
}
```

当出现问题时，`success` 为 `false`，并且 `error` 包含 `code` 和 `message`：

```json
{
  "id": 12,
  "type": "result",
  "success": false,
  "error": {
    "code": "invalid_format",
    "message": "Message incorrectly formatted: required key not provided"
  }
}
```

错误代码包括 `invalid_format`、`not_found`、`not_allowed`、`not_supported`、`unauthorized`、`unknown_command`、`id_reuse`、`home_assistant_error`、`service_validation_error`、`template_error`、`timeout` 和 `unknown_error`。当错误来自带有翻译信息的 `HomeAssistantError` 时，错误还会包含 `translation_domain`、`translation_key` 和 `translation_placeholders`，以便前端能以用户的语言显示它。

## 核心命令

这些是 `websocket_api` 集成本身的命令。

### 订阅事件

```json
{
  "id": 18,
  "type": "subscribe_events",
  "event_type": "state_changed"
}
```

省略 `event_type` 可获取所有事件。该操作以及大多数事件类型都需要管理员权限。每个事件都会以 `event` 类型的消息传入，并带有订阅的 `id`：

```json
{
  "id": 18,
  "type": "event",
  "event": {
    "event_type": "state_changed",
    "data": {
      "entity_id": "light.kitchen",
      "old_state": {},
      "new_state": {}
    },
    "origin": "LOCAL",
    "time_fired": "2026-10-10T10:37:24.265429+00:00",
    "context": {
      "id": "01J9Z7K1M3S8TQ0Y6E4H2B5N7C",
      "parent_id": null,
      "user_id": null
    }
  }
}
```

这里的状态已简化。要跟踪状态，`subscribe_entities` 更高效。

### 取消订阅

结束任何订阅。`subscription` 是启动该订阅的命令的 `id`。

```json
{
  "id": 19,
  "type": "unsubscribe_events",
  "subscription": 18
}
```

### 订阅实体

`subscribe_entities` 是前端跟踪状态的方式。它会先发送用户可读取的所有状态，然后以紧凑格式仅发送更改。传入 `entity_ids` 可限制范围。

```json
{
  "id": 20,
  "type": "subscribe_entities",
  "entity_ids": ["light.kitchen"]
}
```

每条 `event` 消息都包含一个最多有三个键的映射：`a` 表示新增实体及其完整的压缩状态，`c` 表示仅包含更改内容的已更改实体（更改内容在 `+` 下，移除的属性在 `-` 下），`r` 表示已移除实体的 ID。在压缩状态中，`s` 是状态，`a` 是属性，`c` 是上下文，`lc` 是最后更改，`lu` 是最后更新。

### 订阅触发器

**管理员。** 订阅一个或多个[触发器](https://www.hasscn.top/contributors/glossary/trigger/)，格式与自动化中的相同。每次触发器触发时，你都会收到一条 `event` 消息，其中包含触发器变量。

```json
{
  "id": 2,
  "type": "subscribe_trigger",
  "trigger": {
    "trigger": "state",
    "entity_id": "binary_sensor.motion",
    "to": "on"
  }
}
```

### 调用操作

```json
{
  "id": 24,
  "type": "call_service",
  "domain": "light",
  "service": "turn_on",
  "service_data": {
    "brightness": 255
  },
  "target": {
    "entity_id": "light.kitchen"
  }
}
```

`service_data` 和 `target` 是可选的。结果包含此次调用的 `context`。要获取[响应数据](https://www.hasscn.top/contributors/core/integrations/actions/#return-response-data)，请添加 `"return_response": true`。此时结果还会包含 `response`：

```json
{
  "id": 24,
  "type": "result",
  "success": true,
  "result": {
    "context": {
      "id": "01J9Z7K1M3S8TQ0Y6E4H2B5N7C",
      "parent_id": null,
      "user_id": "31ddb597e03147118cf8d2f8fbea5553"
    },
    "response": {}
  }
}
```

### 触发事件

**管理员。** 触发一个事件，可选传入 `event_data`。结果包含 `context`。

```json
{
  "id": 25,
  "type": "fire_event",
  "event_type": "my_integration_button_pressed",
  "event_data": {
    "button_id": "front_door"
  }
}
```

### 获取信息

以下每条命令都只接受 `id` 和 `type`，并在 `result` 中返回其数据：

- `get_states`：用户可读取的所有状态。
- `get_config`：[核心配置](https://www.hasscn.top/contributors/core/internals/hass/#the-core-configuration)。
- `get_services`：所有操作及其描述。
- `get_panels`：已注册的面板。这一条来自 `frontend` 集成。

### Ping

发送 `{"id": 19, "type": "ping"}`，服务器会回复 `{"id": 19, "type": "pong"}`。可将其用作心跳，以检查连接是否仍然存活。

### 验证配置

`validate_config` 会像它们属于某个自动化一样检查 `triggers`、`conditions` 和 `actions`。
每个键都是可选的，并且只返回你发送的键。
键的值是项目列表或单个项目。

```json
{
  "id": 30,
  "type": "validate_config",
  "triggers": [{"trigger": "state", "entity_id": "light.kitchen"}],
  "actions": [
    {"delay": 1, "bogus": 2},
    {"wait_for_trigger": [{"trigger": "state"}]}
  ]
}
```

```json
{
  "id": 30,
  "type": "result",
  "success": true,
  "result": {
    "triggers": {"valid": true, "error": null, "errors": []},
    "actions": {
      "valid": false,
      "error": "not a valid option at '[0].bogus'",
      "errors": [
        {
          "message": "not a valid option",
          "path": [0, "bogus"],
          "code": "extra_keys_not_allowed",
          "translation_key": "not_a_valid_option",
          "translation_domain": null,
          "translation_placeholders": {}
        },
        {
          "message": "required key not provided",
          "path": [1, "wait_for_trigger", 0, "entity_id"],
          "code": "required",
          "translation_key": "required",
          "translation_domain": null,
          "translation_placeholders": {}
        }
      ]
    }
  }
}
```

每个键的结果包含三个字段：

- `valid`：当键的值有效时为 `true`。
- `errors`：Home Assistant 在键的值中发现的错误。当值有效时，它是一个空列表。
- `error`：`errors` 的第一项，以一行文本表示；当值有效时为 `null`。当该项有路径时，该行以其结尾。它为不读取 `errors` 的客户端而提供。

`errors` 的每一项都有相同的字段：

- `message`：英文错误信息，不含路径。
- `path`：错误所在位置，以键和列表索引的列表表示。空列表表示错误与整个值有关。
- `code`：错误类型的简短名称，例如缺少键时为 `required`；当错误没有类型名称时为 `null`。
- `translation_key`、`translation_domain` 和 `translation_placeholders`：以用户语言显示错误所需的内容。当设置了 `translation_domain` 时，这三个字段的含义与[命令的错误](https://www.hasscn.top/contributors/core/internals/websocket-api/#results-and-errors)中相同。当只设置了 `translation_key` 时，该键表示一个通用验证错误，例如 `required`。当该键为 `null`，或者你没有它的翻译时，显示 `message`。

`path` 从你为该键发送的值开始，并完全按照你发送该值的方式跟随它。
在示例中，`[0, "bogus"]` 是第一个操作的 `bogus` 键。
键的名称 `actions` 不是路径的一部分。
当你发送的是单个项目而不是列表时，路径没有列表索引：

```json
{
  "id": 31,
  "type": "validate_config",
  "triggers": {"trigger": "state"}
}
```

```json
{
  "id": 31,
  "type": "result",
  "success": true,
  "result": {
    "triggers": {
      "valid": false,
      "error": "required key not provided at 'entity_id'",
      "errors": [
        {
          "message": "required key not provided",
          "path": ["entity_id"],
          "code": "required",
          "translation_key": "required",
          "translation_domain": null,
          "translation_placeholders": {}
        }
      ]
    }
  }
}
```

该列表包含 Home Assistant 在一次检查中能找到的错误。
有些检查只会在其他方面有效的项目上运行，因此修复已报告的错误可能会发现更多错误。
每次更改后都要再次验证，并且不要依赖各项的顺序，除了 `error` 是第一项之外。

同样的规则适用于任何返回此类 `errors` 列表的地方：路径从被验证的值开始。
如果[命令的错误](https://www.hasscn.top/contributors/core/internals/websocket-api/#results-and-errors)将来获得 `errors` 列表，其路径从命令消息开始。

### 使用目标

这些命令接受与操作调用相同格式的 `target`，其中包含 `entity_id`、`device_id`、`area_id`、`floor_id` 和 `label_id`。目标可以有一个使用相同键的 `exclude` 块，结果会省略与其匹配的任何内容：

- `extract_from_target`：将目标解析为 `referenced_entities`、`referenced_devices` 和 `referenced_areas`，并在 `missing_devices`、`missing_areas`、`missing_floors` 和 `missing_labels` 下列出不存在的内容。使用 `"expand_group": true` 时，组会被其成员替换。默认为 `false`。
- `get_triggers_for_target`、`get_conditions_for_target` 和 `get_services_for_target`：返回适用于目标中至少一个实体的触发器、条件或操作，例如 `light.turn_on`。在这里，`expand_group` 默认为 `true`。

### 更多命令

核心命令还包括 `render_template`、`subscribe_condition`、`test_condition`、`execute_script`、`entity/source`、`manifest/list`、`manifest/get` 和 `integration/setup_info`。除此之外，几乎所有带 UI 的集成都会注册自己的命令。应用和其他客户端依赖的少数命令将在下面的[集成命令](https://www.hasscn.top/contributors/core/internals/websocket-api/#integration-commands)中介绍。对于其余命令，前端源代码是查看它们如何被调用的最佳位置。

## 集成命令

这些命令并非来自 `websocket_api` 本身，而是来自前端加载时始终会加载的集成。配套应用和其他客户端会使用它们，因此其格式是一种约定。

### 列出用于显示的实体

`config/entity_registry/list_for_display` 来自 `config` 集成。它以紧凑格式返回实体注册表：仅包含客户端显示实体所需的内容，并使用短键来保持消息较小。任何已身份验证的用户都可以调用它。它不接受参数。

```json
{
  "id": 40,
  "type": "config/entity_registry/list_for_display"
}
```

```json
{
  "id": 40,
  "type": "result",
  "success": true,
  "result": {
    "entity_categories": {"0": "config", "1": "diagnostic"},
    "entities": [
      {
        "ei": "light.living_room",
        "pl": "hue",
        "ai": "living_room",
        "lb": [],
        "di": "a1b2c3d4e5f6",
        "np": "area",
        "hn": true,
        "en": "Ceiling"
      },
      {
        "ei": "sensor.living_room_signal",
        "pl": "esphome",
        "lb": [],
        "di": "f6e5d4c3b2a1",
        "np": "device",
        "tk": "signal",
        "ec": 1,
        "hn": true,
        "dp": 0
      }
    ]
  }
}
```

`entity_categories` 将数字映射到[实体类别](https://www.hasscn.top/contributors/core/entities/registry/)。实体在 `ec` 中使用该数字引用其类别，而不是重复字符串。JSON 键始终是字符串，因此数字会以 `"0"` 和 `"1"` 的形式出现。

`entities` 包含注册表中所有未禁用的实体。无论禁用者是谁，已禁用的实体都会被省略。没有注册表条目的实体，例如没有唯一 ID 的实体，也不在列表中。每个实体都有这些键。只有 `ei`、`pl` 和 `lb` 始终存在。其他键在没有值时会被省略。

| 键 | 类型 | 含义 |
| --- | --- | --- |
| `ei` | 字符串 | 实体 ID。 |
| `pl` | 字符串 | 平台：提供该实体的集成，例如 `hue`。 |
| `lb` | 字符串列表 | 实体的标签 ID。没有标签时为空列表。 |
| `ai` | 字符串 | 实体本身被分配到的区域 ID。当实体仅从其设备获取区域时，不设置此项。 |
| `di` | 字符串 | 实体所属设备的 ID。 |
| `np` | 字符串 | 构建实体完整名称时接下来使用哪个名称：当实体有自己的区域时为 `area`，否则当它属于某个设备时为 `device`。 |
| `ic` | 字符串 | 用户选择的图标，例如 `mdi:lightbulb`。它会覆盖状态的图标。 |
| `tk` | 字符串 | 实体的翻译键，用于翻译其名称和状态。 |
| `ec` | 数字 | 实体类别，作为 `entity_categories` 的键。 |
| `hb` | 布尔值 | 当实体被用户或集成隐藏时为 `true`。 |
| `hn` | 布尔值 | 当实体[使用 `has_entity_name`](https://www.hasscn.top/contributors/core/entities/naming/) 时为 `true`，因此其名称不包含设备名称。 |
| `en` | 字符串 | 实体名称。用户设置的名称，否则为来自集成的名称。对于不使用 `has_entity_name` 的集成，如果来自集成的名称以设备名称开头，则会从开头去掉设备名称。 |
| `dp` | 数字 | 仅传感器：要显示的小数位数。用户设置的精度，否则为集成建议的精度。 |

要获取包含所有字段的完整注册表条目，请使用 `config/entity_registry/list`（所有条目）或 `config/entity_registry/get_entries`（`entity_ids` 列表对应的条目）。

### 将实体暴露给语音助手

`homeassistant` 集成会跟踪哪些实体暴露给哪些语音助手。这些命令用于管理该设置。所有这些命令都需要管理员权限。

这些助手由以下 ID 标识，命令不接受其他 ID：

- `conversation`：Assist
- `cloud.alexa`：通过 Home Assistant Link 的 Amazon Alexa
- `cloud.google_assistant`：通过 Home Assistant Link 的 Google Assistant

#### 暴露或取消暴露实体

`homeassistant/expose_entity` 将一个或多个实体暴露给一个或多个助手，或取消暴露。更改会立即生效。

```json
{
  "id": 41,
  "type": "homeassistant/expose_entity",
  "assistants": ["conversation", "cloud.alexa"],
  "entity_ids": ["light.living_room", "sensor.outside"],
  "should_expose": true
}
```

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `assistants` | 字符串列表 | 必填。要更改其设置的助手。 |
| `entity_ids` | 字符串列表 | 必填。要更改的实体。这些 ID 不会与现有实体进行核对。 |
| `should_expose` | 布尔值 | 必填。`true` 表示暴露，`false` 表示取消暴露。 |

结果为 `null`。

#### 列出已暴露的实体

`homeassistant/expose_entity/list` 不接受参数，并返回至少暴露给一个助手的实体。每个实体都映射到其暴露给的助手，值始终为 `true`。实体未暴露给的助手会被省略，未暴露给任何助手的实体也会被省略。

```json
{
  "id": 42,
  "type": "homeassistant/expose_entity/list"
}
```

```json
{
  "id": 42,
  "type": "result",
  "success": true,
  "result": {
    "exposed_entities": {
      "light.living_room": {
        "conversation": true,
        "cloud.alexa": true
      },
      "sensor.outside": {
        "conversation": true
      }
    }
  }
}
```

该列表包含已存储的内容。当有人暴露或取消暴露某个实体时，Home Assistant 会存储该实体的设置，并且在助手第一次询问是否可以使用该实体时也会存储。在此之前，即使下面的默认规则会暴露该实体，它也不在列表中。

#### 默认暴露新实体

每个助手都有一个设置，决定新实体是否会自动暴露给它。`homeassistant/expose_new_entities/get` 会读取某个 `assistant` 的该设置：

```json
{
  "id": 43,
  "type": "homeassistant/expose_new_entities/get",
  "assistant": "conversation"
}
```

```json
{
  "id": 43,
  "type": "result",
  "success": true,
  "result": {
    "expose_new": true
  }
}
```

在更改之前，该设置对 `conversation` 为 `true`，对其他助手为 `false`。

`homeassistant/expose_new_entities/set` 会更改该设置。`assistant` 和 `expose_new`（布尔值）均为必填。结果为 `null`。

```json
{
  "id": 44,
  "type": "homeassistant/expose_new_entities/set",
  "assistant": "cloud.alexa",
  "expose_new": true
}
```

开启该设置后，并非每个新实体都会被暴露。当实体没有实体类别且未隐藏，并且满足以下条件之一时，会默认暴露：

- 其域为 `climate`、`cover`、`fan`、`humidifier`、`light`、`media_player`、`scene`、`switch`、`todo`、`vacuum` 或 `water_heater`。
- 它是设备类别为 `door`、`garage_door`、`lock`、`motion`、`opening`、`presence` 或 `window` 的二进制传感器。
- 它是设备类别为 `aqi`、`carbon_monoxide`、`carbon_dioxide`、`humidity`、`pm10`、`pm25`、`temperature` 或 `volatile_organic_compounds` 的传感器。

## 添加你自己的命令

集成使用 `websocket_api.async_register_command` 注册命令，通常是在 `async_setup` 中。命令名称应基于你的域，例如 `my_integration/devices`。

```python
from typing import Any

import probatio

from homeassistant.components import websocket_api
from homeassistant.core import HomeAssistant, callback
from homeassistant.helpers.typing import ConfigType


async def async_setup(hass: HomeAssistant, config: ConfigType) -> bool:
    """Set up my integration."""
    websocket_api.async_register_command(hass, websocket_list_devices)
    return True


@websocket_api.websocket_command(
    {
        probatio.Required("type"): "my_integration/devices",
        probatio.Optional("include_offline", default=False): bool,
    }
)
@websocket_api.async_response
async def websocket_list_devices(
    hass: HomeAssistant,
    connection: websocket_api.ActiveConnection,
    msg: dict[str, Any],
) -> None:
    """Return the devices of my integration."""
    devices = await async_get_devices(hass, msg["include_offline"])
    connection.send_result(msg["id"], {"devices": devices})
```

- `websocket_command` 设置 schema。消息会在处理程序运行之前进行验证。
- `async_response` 用于协程函数的处理程序。不进行 await 的处理程序可以改为 `@callback`，而不用 `async_response`。
- `require_admin` 将命令限制为管理员。将它放在其他装饰器之上。
- `connection.user` 是用户。对于你代表他们执行的任何操作，请使用 `connection.context(msg)` 作为上下文。请参阅[权限](https://www.hasscn.top/contributors/core/internals/permissions/)。
- `connection.send_result(msg["id"], result)` 回复命令。`connection.send_error(msg["id"], code, message)` 报告错误，使用 `websocket_api` 中的某个代码，例如 `websocket_api.ERR_NOT_FOUND`。

### 订阅

对于流式发送更新的命令，请将结束订阅的函数存储在 `connection.subscriptions[msg["id"]]` 中。当客户端取消订阅或断开连接时，Home Assistant 会调用它。使用 `connection.send_message(websocket_api.event_message(msg["id"], data))` 发送更新。

```python
@callback
@websocket_api.websocket_command(
    {probatio.Required("type"): "my_integration/subscribe"}
)
def websocket_subscribe(
    hass: HomeAssistant,
    connection: websocket_api.ActiveConnection,
    msg: dict[str, Any],
) -> None:
    """Send updates of my integration to the client."""

    @callback
    def forward(data: dict[str, Any]) -> None:
        connection.send_message(
            websocket_api.event_message(msg["id"], data)
        )

    connection.subscriptions[msg["id"]] = async_dispatcher_connect(
        hass, SIGNAL_UPDATE, forward
    )
    connection.send_result(msg["id"])
```

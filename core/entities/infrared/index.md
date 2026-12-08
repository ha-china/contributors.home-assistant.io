# 红外实体

> 在集成之间共享红外硬件，让一个集成负责发送和接收信号，另一个集成知道信号的含义。

Source: https://www.hasscn.top/contributors/core/entities/infrared/

红外域将红外控制拆分为两部分。一些集成拥有硬件：带有红外 LED 或红外接收器的 ESPHome 板或 Broadlink 中枢。另一些集成了解设备：哪些代码可以打开 Dyson 风扇，或切换 Edifier 音箱的输入。有了介于其间的红外域，设备集成可以与任何红外硬件配合工作，而硬件集成不必了解任何具体设备。

共有三种角色：

- **发射器集成（Emitter integration）** 拥有发送红外信号的硬件。它们提供基于 `InfraredEmitterEntity` 的实体。
- **接收器集成（Receiver integration）** 拥有接收红外信号的硬件。它们提供基于 `InfraredReceiverEntity` 的实体。
- **消费者集成（Consumer integration）** 了解设备及其代码。它们不创建红外实体。它们创建常规实体，例如[按钮](https://www.hasscn.top/contributors/core/entities/button/)、[风扇](https://www.hasscn.top/contributors/core/entities/fan/)或[媒体播放器](https://www.hasscn.top/contributors/core/entities/media-player/)，并通过用户选定的发射器或接收器发送或接收，通常是在配置流程中选择。

这些角色如何通过红外域连接：

```mermaid
flowchart TB
    Consumers["<b>Consumer integrations</b><br/>LG Infrared<br/>Samsung Infrared<br/>Dyson Infrared, ..."]

    subgraph infrared["infrared domain"]
        Helpers["<b>Helpers and consumer base classes</b><br/>async_send_command, async_subscribe_receiver,<br/>InfraredEmitterConsumerEntity,<br/>InfraredReceiverConsumerEntity"]
        Bases["<b>Base classes</b><br/>InfraredEmitterEntity<br/>InfraredReceiverEntity"]
    end

    Hardware["<b>Emitter and receiver integrations</b><br/>ESPHome, Broadlink,<br/>ZHA, MQTT, ..."]

    Consumers -->|"use"| Helpers
    Helpers -->|"send through, subscribe to"| Bases
    Hardware -->|"implement"| Bases
```

所有内容都位于 `homeassistant.components.infrared` 中。命令本身来自 [`infrared-protocols`](https://github.com/home-assistant-libs/infrared-protocols) 库。有关无线电信号的相同模式，请参阅[射频实体](https://www.hasscn.top/contributors/core/entities/radio-frequency/)。

## 属性

红外实体没有自己需要实现的属性。每个实体都有的通用属性位于[实体类](https://www.hasscn.top/contributors/core/entities/entity-class/)。

基类为你设置了几项内容：

| 名称 | 值 | 描述 |
| --- | --- | --- |
| `device_class` | `InfraredDeviceClass.EMITTER` 或 `InfraredDeviceClass.RECEIVER` | 由基类设置。没有名称的实体以其设备类命名。 |
| `should_poll` | `False` | 红外实体从不轮询。 |
| `state` | Final | 最后一条命令发送的时间，或订阅者最后一次识别到信号的时间。参见[状态](https://www.hasscn.top/contributors/core/entities/infrared/#states)。 |

两个基类都继承自 `RestoreEntity`，因此最后的时间戳在重启后仍然保留。

## 支持的功能

红外实体没有支持的功能。实体要么是发射器，要么是接收器。如果你的硬件两者兼具，请各创建一个实体。

## 发射器

实现 `async_send_command`。它接收一个 `InfraredCommand`（`infrared-protocols` 的 `Command` 基类，由红外域重新导出），必须将其发送出去，失败时抛出 `HomeAssistantError`。你需要的一切都在命令上：`modulation` 是载波频率（Hz），`get_raw_timings()` 返回以微秒为单位的时序（正值是脉冲，负值是间隔）。

```python
class MyInfraredEmitter(InfraredEmitterEntity):
    async def async_send_command(self, command: InfraredCommand) -> None:
        """Send an IR command."""
```

不要从其他代码中调用此方法。消费者通过 `async_send_command` 辅助函数进行调用，该函数会校验实体、传递上下文，并在成功发送后更新状态。

## 接收器

接收器没有需要实现的方法。当你的硬件接收到信号时，用 `_handle_received_signal` 将其交给基类。基类会调用每个订阅者，并且只有在至少一个订阅者识别出该信号时才更新状态。

```python
class MyInfraredReceiver(InfraredReceiverEntity):
    @callback
    def _on_hardware_signal(self, timings: list[int]) -> None:
        """Pass a signal from the hardware on to subscribers."""
        self._handle_received_signal(InfraredReceivedSignal(timings=timings))
```

`InfraredReceivedSignal` 包含 `timings`（一个 `int` 列表）和可选的 `modulation`。请从事件循环中调用 `_handle_received_signal`。

## 消费者辅助函数

消费者从不持有红外实体的引用。它们使用实体 ID（或注册表 ID）以及以下辅助函数：

| 辅助函数 | 描述 |
| --- | --- |
| `async_get_emitters(hass)` | 所有发射器实体的实体 ID。用它来在配置流程中提供选项。 |
| `async_get_receivers(hass)` | 所有接收器实体的实体 ID。 |
| `async_send_command(hass, entity_id_or_uuid, command, context=None)` | 通过发射器发送命令。当红外域未加载或发射器不存在时抛出 `HomeAssistantError`。 |
| `async_subscribe_receiver(hass, entity_id_or_uuid, signal_callback)` | 对每个信号都会以 `InfraredReceivedSignal` 调用 `signal_callback`。如果回调识别出该信号则返回 `True`，否则返回 `False`。返回一个用于取消订阅的回调。当红外域未加载或接收器不存在时抛出 `HomeAssistantError`。 |

大多数消费者不需要直接使用这些辅助函数，因为有两个基类替它们完成工作：

- `InfraredEmitterConsumerEntity`：设置 `_infrared_emitter_entity_id`，然后调用 `await self._send_command(command)`。该实体仅在发射器可用时可用，并且操作的上下文会被传递。
- `InfraredReceiverConsumerEntity`：设置 `_infrared_receiver_entity_id` 并实现 `_handle_signal(signal)` 回调。如果该信号是面向你的设备的帧，则返回 `True`，即使它不会改变你的实体的状态；否则返回 `False`，例如来自其他设备或协议的帧。基类会在接收器可用时订阅，并在其消失或实体被移除时取消订阅。

请将它们混入到你所在平台的实体类之前，例如 `class MyButton(InfraredEmitterConsumerEntity, ButtonEntity)`。当你重写 `_async_infrared_availability_changed` 以响应可用性变化时，请先调用 `super()`。

> [!NOTE]
> `InfraredEntity` 和 `InfraredEntityDescription` 是发射器类的已弃用别名，并将在 Home Assistant 2027.6 中停止工作。请使用 `InfraredEmitterEntity` 和 `InfraredEmitterEntityDescription`。

## 方法

| 角色 | 方法 | 描述 |
| --- | --- | --- |
| 发射器 | `async_send_command(command)` | 必需。将命令发送到硬件。没有同步版本。 |
| 接收器 | 无 | 当信号到达时调用 `_handle_received_signal(signal)`。 |
| 接收器消费者 | `_handle_signal(signal)` | 必需。处理接收到的信号的回调。如果识别出该信号则返回 `True`，否则返回 `False`。 |

## 状态

发射器的状态是最后一条命令发送的时间。接收器的状态是订阅者最后一次识别到信号的时间。没有任何订阅者识别的信号不会改变它。两者都是带毫秒的 ISO 8601 时间戳，例如 `2026-10-10T08:15:00.123+00:00`，在第一次之前为 `unknown`。状态是最终的：由基类管理。

## 示例

一个消费者按钮，通过用户在配置流程中选择的发射器打开电视。

```python
from infrared_protocols.commands.nec import NECCommand

from homeassistant.components.button import ButtonEntity
from homeassistant.components.infrared import InfraredEmitterConsumerEntity

POWER_ON = NECCommand(address=0x04, command=0x08)


class MyTvPowerButton(InfraredEmitterConsumerEntity, ButtonEntity):
    """Turn on the TV over infrared."""

    _attr_has_entity_name = True
    _attr_translation_key = "power_on"

    def __init__(self, entry_id: str, emitter_entity_id: str) -> None:
        """Initialize the button."""
        self._attr_unique_id = f"{entry_id}_power_on"
        self._infrared_emitter_entity_id = emitter_entity_id

    async def async_press(self) -> None:
        """Send the power on code."""
        await self._send_command(POWER_ON)
```

一个消费者事件实体，当电视遥控器上的按钮被按下时触发，通过用户在配置流程中选择的接收器。来自其他设备或协议的帧返回 `False`。

```python
from infrared_protocols.commands.nec import NECCommand

from homeassistant.components.event import EventEntity
from homeassistant.components.infrared import (
    InfraredReceivedSignal,
    InfraredReceiverConsumerEntity,
)
from homeassistant.core import callback

MY_TV_ADDRESS = 0x04


class MyTvRemoteEvent(InfraredReceiverConsumerEntity, EventEntity):
    """Fire an event when a button on the TV remote is pressed."""

    _attr_has_entity_name = True
    _attr_translation_key = "remote"
    _attr_event_types = ["pressed"]

    def __init__(self, entry_id: str, receiver_entity_id: str) -> None:
        """Initialize the event entity."""
        self._attr_unique_id = f"{entry_id}_remote"
        self._infrared_receiver_entity_id = receiver_entity_id

    @callback
    def _handle_signal(self, signal: InfraredReceivedSignal) -> bool:
        """Handle a received IR signal."""
        command = NECCommand.from_raw_timings(signal.timings)
        if command is None or command.address != MY_TV_ADDRESS:
            return False

        self._trigger_event("pressed", {"command": command.command})
        self.async_write_ha_state()
        return True
```

---
title: 红外实体
description: 在集成之间共享红外硬件，让一个集成负责收发信号，另一个集成知道这些信号的含义。
sidebarLabel: Infrared
sidebarGroup: Remotes and signals
---

红外（infrared）域将红外控制一分为二。一些集成（integration）拥有硬件：例如带有红外 LED 或红外接收器的 ESPHome 开发板或 Broadlink 集线器。另一些集成则了解设备（device）：哪些代码可以打开 Dyson 风扇，或切换 Edifier 音箱的输入源。有了红外域作为中间层，设备集成可以搭配任何红外硬件工作，而硬件集成也无须了解任何具体设备。

共有三种角色：

- **发射器（emitter）集成** 拥有发送红外信号的硬件。它们提供基于 `InfraredEmitterEntity` 的实体。
- **接收器（receiver）集成** 拥有接收红外信号的硬件。它们提供基于 `InfraredReceiverEntity` 的实体。
- **消费者（consumer）集成** 了解设备及其代码。它们不创建红外实体，而是创建常规实体，例如[按钮](/core/entities/button/)、[风扇](/core/entities/fan/)或[媒体播放器](/core/entities/media-player/)，并通过用户（通常在配置流程中）选择的发射器或接收器进行发送或接收。

各角色如何通过红外域连接：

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

所有内容都位于 `homeassistant.components.infrared` 中。命令本身来自 [`infrared-protocols`](https://github.com/home-assistant-libs/infrared-protocols) 库。对于射频信号的相同模式，请参见[射频实体](/core/entities/radio-frequency/)。

## 属性

红外实体没有需要实现的自身属性。每个实体都具有的通用属性请参见[实体类](/core/entities/entity-class/)。

基类会为你设置一些内容：

| 名称 | 值 | 描述 |
| --- | --- | --- |
| `device_class` | `InfraredDeviceClass.EMITTER` or `InfraredDeviceClass.RECEIVER` | Set by the base class. An entity without a name is named after its device class. |
| `should_poll` | `False` | Infrared entities never poll. |
| `state` | Final | The time of the last command sent, or of the last signal a subscriber recognized. See [States](#states). |

两个基类都继承自 `RestoreEntity`，因此最后一次的时间戳能够在重启后保留。

## 支持的功能

红外实体没有支持的功能。一个实体要么是发射器，要么是接收器。如果你的硬件两者都能做，请分别创建一个实体。

## 发射器

实现 `async_send_command`。它接收一个 `InfraredCommand`（`infrared-protocols` 的 `Command` 基类，由红外域重新导出），并且必须将其发送出去，失败时抛出 `HomeAssistantError`。所需的一切都在命令上：`modulation` 是以赫兹为单位的载波频率，`get_raw_timings()` 返回以微秒为单位的时序（正值表示脉冲，负值表示间隔）。

```python
class MyInfraredEmitter(InfraredEmitterEntity):
    async def async_send_command(self, command: InfraredCommand) -> None:
        """Send an IR command."""
```

不要从其他代码中调用此方法。消费者通过 `async_send_command` 辅助函数进行操作，该函数会验证实体、传递上下文，并在发送成功后更新状态。

## 接收器

There is no method to implement on a receiver. When your hardware picks up a signal, hand it to the base class with `_handle_received_signal`. The base class calls every subscriber, and only updates the state if at least one of them recognized the signal.

```python
class MyInfraredReceiver(InfraredReceiverEntity):
    @callback
    def _on_hardware_signal(self, timings: list[int]) -> None:
        """Pass a signal from the hardware on to subscribers."""
        self._handle_received_signal(InfraredReceivedSignal(timings=timings))
```

`InfraredReceivedSignal` 包含 `timings`（一个 `int` 列表）和可选的 `modulation`。请从事件循环中调用 `_handle_received_signal`。

## 消费者辅助函数

消费者从不持有红外实体的引用。它们通过实体 ID（或注册表 ID）以及以下辅助函数进行操作：

| 辅助函数 | 描述 |
| --- | --- |
| `async_get_emitters(hass)` | The entity IDs of all emitter entities. Use it to offer a choice in your config flow. |
| `async_get_receivers(hass)` | The entity IDs of all receiver entities. |
| `async_send_command(hass, entity_id_or_uuid, command, context=None)` | Sends a command through an emitter. Raises `HomeAssistantError` when the infrared domain is not loaded or the emitter does not exist. |
| `async_subscribe_receiver(hass, entity_id_or_uuid, signal_callback)` | Calls `signal_callback` with an `InfraredReceivedSignal` for every signal. The callback returns `True` if it recognized the signal, and `False` otherwise. Returns a callback to unsubscribe. Raises `HomeAssistantError` when the infrared domain is not loaded or the receiver does not exist. |

大多数消费者不需要直接使用这些辅助函数，因为有两个基类会替它们完成工作：

- `InfraredEmitterConsumerEntity`: set `_infrared_emitter_entity_id`, then call `await self._send_command(command)`. The entity is only available while the emitter is, and the context of the action is passed on.
- `InfraredReceiverConsumerEntity`: set `_infrared_receiver_entity_id` and implement the `_handle_signal(signal)` callback. Return `True` if the signal is a frame meant for your device, even if it doesn't change the state of your entity, and `False` otherwise, like for a frame from another device or protocol. The base class subscribes while the receiver is available, and unsubscribes when it goes away or the entity is removed.

将它们混入（mixin）到你平台的实体类之前，例如 `class MyButton(InfraredEmitterConsumerEntity, ButtonEntity)`。当你重写 `_async_infrared_availability_changed` 以响应可用性变化时，请先调用 `super()`。

> [!NOTE]
> `InfraredEntity` 和 `InfraredEntityDescription` 是发射器类的已弃用别名，将在 Home Assistant 2027.6 中停止工作。请使用 `InfraredEmitterEntity` 和 `InfraredEmitterEntityDescription`。

## 方法

| 角色 | 方法 | 描述 |
| --- | --- | --- |
| Emitter | `async_send_command(command)` | Required. Send the command to the hardware. There is no sync variant. |
| Receiver | none | Call `_handle_received_signal(signal)` when a signal arrives. |
| Receiver consumer | `_handle_signal(signal)` | Required. A callback that handles a received signal. Returns `True` if it recognized the signal, and `False` otherwise. |

## 状态

The state of an emitter is the time the last command was sent. The state of a receiver is the time of the last signal that a subscriber recognized. Signals that no subscriber recognizes don't change it. Both are ISO 8601 timestamps with milliseconds, like `2026-10-10T08:15:00.123+00:00`, or `unknown` before the first one. The state is final: the base classes manage it.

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

A consumer event entity that fires when a button on the TV remote is pressed, through a receiver the user picked in the config flow. Frames from other devices or protocols return `False`.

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

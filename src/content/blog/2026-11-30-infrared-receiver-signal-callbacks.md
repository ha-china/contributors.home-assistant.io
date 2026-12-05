---
title: 红外接收器信号回调现在返回 bool
description: 从 Home Assistant Core 2027.1 开始，处理接收到的红外信号的回调必须返回一个 bool，用以表明它们是否识别了该信号。
date: 2026-11-30
authors:
  - Abílio Costa
areas:
  - core
---

从 Home Assistant Core 2027.1 开始，处理接收到的红外信号的回调必须返回一个 `bool`，用以表明它们是否识别了该信号。红外接收器实体（entity）的状态现在只有在至少一个订阅者识别了信号时才会更新。

完整的背景信息请参阅[架构讨论](https://github.com/home-assistant/architecture/discussions/1569)。

<!--truncate-->

## 背景

到目前为止，`InfraredReceiverEntity` 在捕获到每一个红外信号时都会更新其状态，即最后一次接收到信号的时间戳。接收器会拾取噪声、来自无关遥控器的信号以及重复的帧，而每一次都会导致状态变更。

此变更在核心 [PR #195653](https://github.com/home-assistant/core/pull/195653) 中实现。

## 新的约定

以下回调在识别了信号时必须返回 `True`，否则返回 `False`：

- 传递给 `infrared.async_subscribe_receiver` 的回调。
- 传递给 `InfraredReceiverEntity.async_subscribe_received_signal` 的回调。
- `InfraredReceiverConsumerEntity._handle_signal`。

只要信号是发往你的设备的帧，就应始终返回 `True`，即使它不会改变你的实体的状态。对于来自其他设备或协议的帧，返回 `False`。

接收器实体将每个信号传递给所有订阅者，并且只有在至少一个订阅者返回 `True` 时才更新其状态。

## 返回 `None` 的回调

返回 `None` 的回调仍然可以正常工作，但 Home Assistant 会为每个回调记录一次弃用警告。`None` 被视为未识别，因此除非另一个订阅者对该信号返回 `True`，否则该信号不再更新接收器状态。

## 需要修改的内容

当你的回调识别了信号时返回 `True`，在其他所有路径上返回 `False`。

修改前：

```python
@override
@callback
def _handle_signal(self, signal: InfraredReceivedSignal) -> None:
    command = NECCommand.from_raw_timings(signal.timings)
    if command is None or command.address != MY_REMOTE_ADDRESS:
        return

    self._trigger_event(...)
    self.async_write_ha_state()
```

修改后：

```python
@override
@callback
def _handle_signal(self, signal: InfraredReceivedSignal) -> bool:
    command = NECCommand.from_raw_timings(signal.timings)
    if command is None or command.address != MY_REMOTE_ADDRESS:
        return False

    self._trigger_event(...)
    self.async_write_ha_state()
    return True
```

更多细节请参阅[红外实体文档](/core/entities/infrared/#consumer-helpers)。

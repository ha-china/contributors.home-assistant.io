--- 目录 ---  
---  
title: 红外接收器信号回调现在返回布尔值  
description: 从 Home Assistant Core 2027.1 开始，处理接收到的红外信号的回调函数必须返回一个布尔值，以指示是否识别到了该信号。  
date: 2026-11-30  
authors:  
  - Abílio Costa  
areas:  
  - core  

---  

从 Home Assistant Core 2027.1 开始，处理接收到的红外信号的回调函数必须返回一个布尔值（`True` 或 `False`），以表明是否识别到了该信号。红外接收器实体的状态仅会在至少有一个订阅者识别到信号时才会更新。  

有关详细背景信息，请参阅 [架构讨论](https://github.com/home-assistant/architecture/discussions/1569)。  

### 背景  
在此之前，`InfraredReceiverEntity` 会在捕获到每个红外信号时更新其状态以及最后一次接收信号的时间戳。由于接收器可能会接收到噪声、来自无关遥控器的信号或重复的信号帧，这些情况都会导致状态发生变化。  

这一变更已在核心代码中的 [PR #195653](https://github.com/home-assistant/core/pull/195653) 中实现。  

### 新的规范  
以下回调函数在识别到信号时必须返回 `True`，否则返回 `False`：  
- 传递给 `infrared.async.subscribe_receiver` 的回调函数  
- 传递给 `InfraredReceiverEntity.async.subscribe_received_signal` 的回调函数  
- `InfraredReceiverConsumerEntity._handle_signal`  

即使信号不会改变实体的状态，也应在每次接收到针对该设备的信号时返回 `True`；对于来自其他设备或协议的信号，则返回 `False`。  

接收器实体会将每个信号发送给所有订阅者，并且仅当至少有一个订阅者返回 `True` 时才会更新其状态。  

### 返回 `None` 的回调函数  
返回 `None` 的回调函数仍然可以正常工作，但 Home Assistant 会为每次调用此类回调记录一条弃用警告。`None` 表示信号未被识别，因此除非有其他订阅者返回 `True`，否则信号不会更新接收器的状态。  

### 需要做的修改  
当您的回调函数识别到信号时，返回 `True`；在其他情况下返回 `False`。  

**修改前:**  
```python  
ZZCODEBLOCK0ZZ  
```  
**修改后:**  
```python  
ZZCODEBLOCK1ZZ  
```  

更多详细信息请参阅 [红外接收器实体文档](/core/entities/infrared/#consumer-helpers)。

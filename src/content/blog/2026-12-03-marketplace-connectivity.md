---
title: "按连接方式筛选市场"
description: "自定义集成现在可以声明它们的连接方式，例如 Zigbee、Bluetooth 或云端，而市场允许用户据此进行筛选。"
date: 2026-12-03
authors:
  - Paulus Schoutsen
areas:
  - core
  - marketplace
---

手头有 Zigbee 网关棒，或者 Bluetooth 代理？那么你对一个集成的第一个问题往往是：它能配合我现有的设备使用吗？

核心中的大多数集成已经回答了这个问题。它们的清单中有一个 `connectivity` 键，其值是一个列表，例如 `zigbee`、`bluetooth` 或 `cloud`，并且它们的文档页面会显示出来。现在，自定义集成也可以加入其中。

## 在市场里

市场目录现在会读取自定义集成的 `connectivity`，并且市场在分类筛选器旁边新增了连接方式筛选器。选择 Zigbee，你就会看到使用 Zigbee 通信的集成。

## 自定义集成

把这个键添加到你的清单中：

```json title="manifest.json"
{
  "connectivity": ["bluetooth", "cloud"]
}
```

列出你的集成与其设备或服务通信的所有方式。使用协议，而不是其底层的无线电技术：运行在 Thread 上的 Matter 设备应写作 `matter`，而不是 `thread`。[集成连接方式](/core/integrations/connectivity/) 列出了所有取值，以及如何选择。

该键是可选的。Hassfest 会对它不认识的值发出警告，[HACS action](https://github.com/hacs/action) 会因它而失败，而目录则会忽略它。因此请对照列表确认准确拼写。[清单参考](/core/integrations/manifest/#connectivity) 中有详细信息。

添加你的连接方式，那些正在寻找能配合自己环境使用的集成的人就能找到它。

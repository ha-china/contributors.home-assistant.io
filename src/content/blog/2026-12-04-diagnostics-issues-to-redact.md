---
title: 在诊断信息中隐去修复问题数据
description: 集成可以在 diagnostics.py 中定义 ISSUE_KEYS_TO_REDACT，以隐去其诊断信息中所包含的修复问题里的敏感数据。
date: 2026-12-04
authors:
  - Erik Montnémery
areas:
  - core
---

自 Home Assistant Core 2025.8 起，配置条目和设备[诊断信息](/core/integrations/diagnostics/)会包含该集成的修复问题。对于[持久性](/core/integrations/repairs/#persistence)问题，这包括其 `translation_placeholders` 和 `data`。你的 `async_get_config_entry_diagnostics` 和 `async_get_device_diagnostics` 所隐去的键并不适用于它们。

自 Home Assistant Core 2027.1 起，集成可以通过在其 `diagnostics.py` 中定义 `ISSUE_KEYS_TO_REDACT` 来隐去它们：

```python title="diagnostics.py"
from homeassistant.const import CONF_HOST

ISSUE_KEYS_TO_REDACT = {CONF_HOST, "config"}
```

Home Assistant 会使用这些键，将集成中每个问题的 `translation_placeholders` 和 `data` 传入 `async_redact_data`。问题的其他字段（例如其 `issue_id`）永远不会被隐去。

## 需要做什么

如果你的集成创建的持久性问题在其翻译占位符或数据中包含敏感数据，请将这些键添加到 `ISSUE_KEYS_TO_REDACT`。没有此类问题的集成无需做任何更改。

更多详情，请参阅[隐去修复问题](/core/integrations/diagnostics/#redact-repair-issues)。

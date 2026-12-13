---
title: OAuth 2.0 设备授权许可
description: OAuth 2.0 辅助模块现在支持设备授权许可（RFC 8628），适用于不提供授权码许可的提供商，并且实现基类已按许可类型拆分。
date: 2026-12-09
authors:
  - Erwin Douna
areas:
  - core
---

OAuth 2.0 辅助模块现在除了已支持的授权码许可之外，还支持设备授权许可（[RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)）。使用设备流程时，Home Assistant 会请求设备码，向用户显示一个短码和一个验证 URL，并轮询提供商，直到用户在另一台设备上批准该请求。

仅对不提供授权码许可的提供商使用此流程。当提供商同时支持两者时，优先使用授权码许可，并且一个集成只实现一种许可，绝不两者都实现。这遵循[架构讨论 #1299](https://github.com/home-assistant/architecture/discussions/1299)。

现有集成无需任何更改。此功能在 core 的 [PR #161715](https://github.com/home-assistant/core/pull/161715) 中实现。

## 实现设备流程

### 应用程序凭据平台

设备流程集成自带公开的客户端 ID，因此用户无需为其添加应用程序凭据，它也不会出现在应用程序凭据对话框中。该平台不实现 `async_get_authorization_server`，而是实现两个函数：

```python
"""Application credentials platform for Example."""

from homeassistant.components.application_credentials import (
    DeviceFlowAuthorizationServer,
    DeviceFlowClientCredential,
)
from homeassistant.core import HomeAssistant


async def async_get_device_flow_authorization_server(
    hass: HomeAssistant,
) -> DeviceFlowAuthorizationServer:
    """Return the device authorization server."""
    return DeviceFlowAuthorizationServer(
        device_authorization_url="https://example.com/oauth/device/code",
        token_url="https://example.com/oauth/token",
    )


async def async_get_device_flow_client_credential(
    hass: HomeAssistant,
) -> DeviceFlowClientCredential:
    """Return the public client of the integration."""
    return DeviceFlowClientCredential(client_id="example-public-client-id")
```

`device_authorization_url` 是设备授权端点，Home Assistant 在此请求设备码和用户码。平台必须同时实现这两个函数，并且不能同时实现 `async_get_authorization_server` 或 `async_get_auth_implementation`。

### 配置流程

配置流程继承 `AbstractOAuth2DeviceFlowHandler`。设备授权请求的作用域和其他参数放在 `extra_authorize_data` 中：

```python
"""Config flow for Example."""

import logging
from typing import Any

from homeassistant.helpers import config_entry_oauth2_flow

from .const import DOMAIN


class OAuth2FlowHandler(
    config_entry_oauth2_flow.AbstractOAuth2DeviceFlowHandler, domain=DOMAIN
):
    """Config flow to handle Example OAuth2 authentication."""

    DOMAIN = DOMAIN

    @property
    def logger(self) -> logging.Logger:
        """Return logger."""
        return logging.getLogger(__name__)

    @property
    def extra_authorize_data(self) -> dict[str, Any]:
        """Extra data for the device authorization request."""
        return {"scope": "offline_access"}
```

在 Home Assistant 等待用户期间，流程会显示一个进度步骤，其中包含短码和验证 URL。该文本在所有集成之间共享，因此集成无需为其添加任何字符串。

当用户批准后，辅助模块会调用 `async_oauth_create_entry`，与授权码流程完全一致。创建的配置条目以相同方式存储令牌，因此 `OAuth2Session` 和令牌刷新可照常工作。有两处是设备流程特有的：

- 没有 `expires_in` 的令牌（某些提供商会签发此类令牌）被视为永不过期。
- 刷新没有 `refresh_token` 的令牌会引发 `ConfigEntryAuthFailed`，从而启动重新认证。

## OAuth 2.0 辅助类的变更

`AbstractOAuth2Implementation` 过去只描述授权码许可。现在它被拆分：

- `AbstractOAuth2BaseImplementation` 包含所有许可共有的内容：`name`、`domain` 和令牌刷新。
- `AbstractAuthorizationCodeImplementation` 增加了 `async_generate_authorize_url` 和 `async_resolve_external_data`。
- `DeviceFlowImplementation` 在基类之上实现设备授权许可。

`AbstractOAuth2Implementation` 仍作为 `AbstractAuthorizationCodeImplementation` 的别名提供，因此继承它的实现可照常工作，无需更改。

处理任意许可实现的函数和类现在使用 `AbstractOAuth2BaseImplementation` 作为类型：`async_register_implementation`、`async_get_implementations`、`async_add_implementation_provider` 和 `OAuth2Session`。`async_get_config_entry_implementation` 现在也返回基类，因为它同时服务于两种许可。使用旧类型标注这些结果的自定义集成可能需要更新其标注才能通过类型检查，而对这些结果调用授权码专用方法（如 `async_generate_authorize_url`）的代码需要先收窄类型；运行时没有任何变化。

更多详情请参阅 [OAuth 2.0 文档](/core/integrations/oauth2/#the-device-authorization-grant)。

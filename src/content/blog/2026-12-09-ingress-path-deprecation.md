---
title: "X-Ingress-Path 已弃用，改用 X-Forwarded-Prefix"
description: "如果你的应用使用 ingress，你可能需要更新它。Home Assistant 2026.12 新增了 X-Forwarded-Prefix 请求头，并弃用了 X-Ingress-Path，后者将在 Home Assistant 2027.12 中移除。"
date: 2026-12-09
authors:
  - Felipe Santos
areas:
  - apps
---

如果你开发的应用使用了 [ingress](/apps/guides/ingress/)，你可能需要更新它。从 Home Assistant 2026.12 起，每个 ingress 请求都会带有一个新的请求头 `X-Forwarded-Prefix`，它告诉你的应用该应用是在哪个路径下提供服务的。在此之前，应用通常从 `X-Ingress-Path` 获取该路径，而该请求头已被弃用，并将在 Home Assistant 2027.12 中移除。

<!--truncate-->

## 该路径的用途

使用 ingress 时，浏览器会在类似 `/api/hassio_ingress/<token>/` 的路径下打开你的应用。该路径（也称为前缀）会在请求到达你的应用之前被移除。当浏览器请求 `/api/hassio_ingress/<token>/static/app.js` 时，你的 Web 服务器只会看到 `/static/app.js`。

相对 URL 无需知道前缀即可正常工作。但你的应用在构建绝对 URL 时（例如用于重定向）确实需要它。Supervisor 会为每个已安装的应用生成一个随机令牌，因此你无法硬编码该前缀。Home Assistant 改为通过请求头发送它。

`X-Ingress-Path` 是 Home Assistant 特有的，因此应用必须在其自身代码或代理配置中处理它。`X-Forwarded-Prefix` 具有相同的值，并且许多 Web 框架和反向代理可以为你应用它，例如使用 `ProxyFix(x_prefix=1)` 的 Werkzeug，或使用 `server.forward-headers-strategy=framework` 的 Spring Boot。

## 检查你的应用是否受影响

在你的应用中搜索 `X-Ingress-Path`，包括其 Web 服务器或代理的配置。它也可能写作 `HTTP_X_INGRESS_PATH`（如 Python WSGI 和 PHP 中），或 `$http_x_ingress_path`（如 nginx 中）。

如果你找到了它，请继续阅读下一节。

如果你没有找到它，你的应用仍可能受到影响。某些软件在配置为信任代理后，会自行应用 `X-Forwarded-Prefix`，例如使用 `server.forward-headers-strategy=framework` 的 Spring Boot、使用 `ProxyFix(x_prefix=1)` 的 Werkzeug，或配置了受信任代理的 Laravel 和 Symfony。如果你的应用在其自身的代理（如 nginx）后面运行这类软件，并且该代理会重写路径，那么该软件现在会收到一个它以前收不到的前缀。此时页面会指向错误的 URL 并加载失败。要保留旧行为，请在你的代理中移除该请求头。在 nginx 中：

```nginx
proxy_set_header X-Forwarded-Prefix "";
```

如果以上两种情况都不适用，你无需做任何更改。

## 该怎么做

如果 `X-Forwarded-Prefix` 可用，就读取它；如果不可用，则回退到 `X-Ingress-Path`。这样，你的应用在 2026.12 之前的版本上仍能正常工作，同时也为 2027.12 做好了准备。

例如，在 Python 中：

```python
prefix = (
    request.headers.get("X-Forwarded-Prefix")
    or request.headers.get("X-Ingress-Path")
    or ""
)
```

在 nginx 中，将以下内容添加到 `http` 块中，并在你现在使用 `$http_x_ingress_path` 的地方改用 `$ingress_prefix`：

```nginx
map $http_x_forwarded_prefix $ingress_prefix {
    default $http_x_forwarded_prefix;
    ""      $http_x_ingress_path;
}
```

如果你的框架或代理已经应用了 `X-Forwarded-Prefix`，请确保你自己的代码仅在 `X-Forwarded-Prefix` 缺失时才添加 `X-Ingress-Path`。否则，前缀会在你的 URL 中出现两次，例如 `/api/hassio_ingress/<token>/api/hassio_ingress/<token>/static/app.js`。

## 在信任 X-Forwarded-Prefix 之前

2026.12 之前的版本不会设置 `X-Forwarded-Prefix`，但当客户端发送它时，这些版本会将其传递下去。你的应用必须在其 `config.yaml` 中要求 2026.12.0，才能信任该请求头：

```yaml
homeassistant: 2026.12.0
```

从该版本起，Home Assistant 会替换客户端发送的任何 `X-Forwarded-Prefix`。只要你的应用仅接受来自 `172.30.32.2` 的连接，你就可以像信任 `X-Ingress-Path` 一样信任它，并且可以移除回退逻辑。

使用较旧版本的用户在更新 Home Assistant 之前，无法更新到要求 2026.12.0 的应用版本。如果你目前仍想继续支持他们，请保留回退逻辑，并且不要将该值用于任何与安全相关的事情。

## 时间线

1. Home Assistant 2026.12 新增 `X-Forwarded-Prefix` 并弃用 `X-Ingress-Path`（[home-assistant/core#193747](https://github.com/home-assistant/core/pull/193747)）。
2. Home Assistant 2027.12 移除 `X-Ingress-Path`。

# 集成清单

> manifest.json 的每一个键、它的作用以及它接受哪些值。

Source: https://www.hasscn.top/contributors/core/integrations/manifest/

每个集成都有一个[清单（manifest）](https://www.hasscn.top/contributors/glossary/manifest/)：集成文件夹中的一个 `manifest.json` 文件，告诉 Home Assistant 这个集成是什么、需要什么，以及如何被发现。Home Assistant 在加载任何代码之前会先读取它。

下面是 AirGradient 集成的清单：

```json
{
  "domain": "airgradient",
  "name": "AirGradient",
  "codeowners": ["@airgradienthq", "@joostlek"],
  "config_flow": true,
  "documentation": "https://www.home-assistant.io/integrations/airgradient",
  "integration_type": "device",
  "iot_class": "local_polling",
  "quality_scale": "platinum",
  "requirements": ["airgradient==0.10.0"],
  "zeroconf": ["_airgradient._tcp.local."]
}
```

Hassfest 是核心的校验脚本，它会检查每一个清单。它要求键必须排序：先是 `domain`，然后是 `name`，其余所有键按字母顺序排列。运行 `python3 -m script.hassfest` 来检查你的清单，它会为你排序键。

## 必需的键

### domain

集成的简短、唯一名称，由小写字母、数字和下划线组成，例如 `mobile_app`。它必须与清单所在文件夹的名称一致，且永远不能更改：配置条目、实体 ID 以及用户的自动化都引用它。

### name

用户看到的名称。使用产品或服务的名称，并遵循以下规则：

- 如果某个产品或服务同时有本地集成和云端集成，云端集成会在名称后加上 "Cloud"，例如 **LIFX Cloud**。
- 本地集成（或同时支持本地和云端的集成）使用普通名称，例如 **LIFX**。不要加上 "Local"。
- 对于本质上基于云端的产品或服务，其集成直接使用其名称，例如 **iCloud**，而不是 **iCloud Cloud**。

### codeowners

一组 GitHub 用户名或团队名称，例如 `["@frenck"]`，即负责该集成的人员。他们会收到问题和拉取请求的通知。至少要把你自己加进去。质量等级达到 Silver 及以上的集成必须至少有一位集成负责人。

### documentation

文档的 URL。对于核心中的集成，这是 `https://www.home-assistant.io/integrations/<domain>`。自定义集成必须指向它自己的文档，并通过 `https` 提供。

### iot_class

[IoT 类别](https://www.hasscn.top/contributors/glossary/iot-class/)：集成如何与设备或服务通信。每个连接到某物的集成都需要。

| 值 | 含义 |
| --- | --- |
| `local_polling` | 直接与设备通信，并按一定间隔请求更新 |
| `local_push` | 直接与设备通信，由设备在发生变化时通知 Home Assistant |
| `cloud_polling` | 通过云端，并按一定间隔请求更新 |
| `cloud_push` | 通过云端，由云端在发生变化时通知 Home Assistant |
| `assumed_state` | Home Assistant 无法获取状态，因此假定为最后一次命令的状态 |
| `calculated` | 不与任何东西通信，自行计算结果 |

## 设置与类型

### integration_type

集成的性质。核心中带配置流程的集成必须设置它。当它缺失时，Home Assistant 会将集成视为 `hub`，但无论如何都要设置它。

| 值 | 用于 |
| --- | --- |
| `device` | 每个配置条目对应单个设备，例如 ESPHome |
| `hub` | 通往多个设备或服务的网关，例如 Philips Hue |
| `service` | 每个配置条目对应单个服务，例如 DuckDNS |
| `helper` | 帮助用户完成自动化的实体，例如导数或组 |
| `entity` | 基本的实体平台，例如 `sensor` 或 `light`。一般不应使用。 |
| `hardware` | 硬件集成，例如 Raspberry Pi。一般不应使用。 |
| `system` | 保留给系统集成。一般不应使用。 |
| `virtual` | 本身不是集成，而是指向另一个集成。参见[虚拟集成](https://www.hasscn.top/contributors/core/integrations/manifest/#virtual-integrations)。 |

`hub` 与 `device` 或 `service` 的区别在于一个配置条目代表什么：hub 提供对许多设备或服务的访问，其他类型则恰好提供一个。

### categories

人们在网站、应用和 Marketplace 的集成页面上找到该集成所依据的类别。每一项是一个类别，例如 `energy`，或带子类别的类别，例如 `energy.meters_monitoring`。第一项是主要类别：最能说明该集成用途的类别。

下面是 Shelly 集成的类别：

```json title="manifest.json"
{
  "categories": [
    "plugs_switches",
    "lighting.bulbs_lamps",
    "energy.meters_monitoring"
  ]
}
```

Hassfest 检查：

- 有一到三个条目，且没有重复。
- 每个条目都是已知的类别或子类别。
- 不会把某个类别和它自己的子类别并列列出，例如 `energy` 与 `energy.meters_monitoring` 并列。
- 实体、系统和虚拟集成没有这个键。
- 核心中其他所有集成都有这个键。对于自定义集成，它是可选的。

这些检查大多需要核心中的类别列表，因此 hassfest 只在核心检出目录内校验时才运行它们。面向自定义集成的 hassfest GitHub action 会这样做。对于自定义集成，未知类别在 hassfest 中是警告而不是错误，因此核心中发生变化的类别不会让你的仓库中的 hassfest 失败。[HACS action](https://www.hasscn.top/contributors/marketplace/reference/validation/) 则会在类别未知时失败。

参见[集成类别](https://www.hasscn.top/contributors/core/integrations/categories/)了解所有类别，以及如何选择正确的类别。

### connectivity

Home Assistant 如何访问该集成的设备或服务，例如 `zigbee`、`bluetooth` 或 `cloud`。列出该集成能够访问它们的每一种方式。

下面是 devolo Home Control 集成的连接方式。它登录 devolo 云端，并通过 devolo 网关控制 Z-Wave 设备：

```json title="manifest.json"
{
  "connectivity": ["cloud", "zwave"]
}
```

Hassfest 检查：

- 至少有一个条目，且没有重复。
- 每个条目都是已知的连接方式值。
- 实体和系统集成没有这个键。
- 虚拟集成没有这个键。它们会显示所指向的集成的连接方式。

这个键是可选的，对于核心中的集成也是如此。与类别类似，hassfest 只在核心检出目录内检查这些值，对于自定义集成，未知值只会作为警告而不是错误。[HACS action](https://www.hasscn.top/contributors/marketplace/reference/validation/) 则会在值未知时失败。

人们会在核心集成的文档页面上以及 Marketplace 中看到连接方式，Marketplace 可以据此筛选自定义集成。Marketplace 目录会略去它不认识的值。

参见[集成连接方式](https://www.hasscn.top/contributors/core/integrations/connectivity/)了解所有值，以及如何选择正确的值。

### config_flow

当集成带有 `config_flow.py` 时，设置 `"config_flow": true`，这样用户就能从 UI 添加它。参见[配置流程](https://www.hasscn.top/contributors/core/integrations/config-flow/)。

### single_config_entry

当集成只支持一个配置条目时，设置 `"single_config_entry": true`。Home Assistant 随后会阻止用户添加第二个。

## 依赖与需求

### requirements

集成所需的 Python 包列表，采用 `pip` 格式并固定到确切版本，例如 `["airgradient==0.10.0"]`。Home Assistant 会在加载集成之前安装它们。如果安装失败，集成将不会加载。

自定义集成只应列出 Home Assistant 本身尚未作为依赖的包。

在开发库的过程中，你可以针对尚未发布到 PyPI 的版本测试你的集成。自行安装它，并告诉 Home Assistant 不要替换它。在你的核心检出目录中运行以下命令，并将库放在其旁边的文件夹中：

```shell
uv pip install -e ../my-library
hass --skip-pip-packages my-library
```

要完全阻止 Home Assistant 安装或替换任何包，请改用 `hass --skip-pip` 启动它。

在开发容器中，检出目录旁边的文件夹并不存在：参见[在 Home Assistant 中试用你的库](https://www.hasscn.top/contributors/core/integrations/api-library/#try-your-library-in-home-assistant)。

或者将需求指向某个 git 引用，它可以是分支、标签或提交：

```json
{
  "requirements": [
    "my-library@git+https://github.com/me/my-library.git@my-branch"
  ]
}
```

不要提交带有 git 需求的拉取请求。请先将库发布到 PyPI。

### dependencies

必须在此集成加载之前完成设置的其他集成。当你的集成离开另一个集成就无法工作时使用它，例如因为它需要 webhook（`webhook`）或 MQTT 连接（`mqtt`）。它并不保证另一个集成的配置条目已经设置完成。

### after_dependencies

你的集成可以使用、但并非必需的集成。如果它们已配置，Home Assistant 会先设置它们。无论是否配置，它们的依赖都会被安装，因此你可以安全地从它们导入。例如，`camera` 列出了 `media_player`：如果 `media_player` 已配置，它会在 `camera` 之前加载；如果没有配置，`camera` 仍会照常加载。

Hassfest 检查你所导入的集成是否列在 `dependencies` 或 `after_dependencies` 中，但有例外。你可以从实体平台集成（例如 `sensor` 或 `light`）以及一组内部集成（例如 `webhook` 或 `zone`）导入，而无需列出它们。完整列表是 [`script/hassfest/dependencies.py`](https://github.com/home-assistant/core/blob/dev/script/hassfest/dependencies.py) 中的 `ALLOWED_USED_COMPONENTS`。这只涵盖导入：如果你的集成需要其中一个完成设置，例如 `webhook`，仍然要列出它。绝不要在 `dependencies` 中列出 `homeassistant` 或 `persistent_notification`。它们总是会被加载，hassfest 会在那里拒绝它们。核心中的集成只能列出核心中的其他集成。自定义集成也可以列出其他自定义集成。

### loggers

你的依赖在调用 `logging.getLogger` 时使用的日志记录器名称列表，例如 `["aiohue"]`。Home Assistant 用它把库的日志消息关联到你的集成，例如当用户为其启用调试日志时。

## 质量与状态

### quality_scale

集成达到的[集成质量等级](https://www.hasscn.top/contributors/core/quality-scale/)层级：`bronze`、`silver`、`gold` 或 `platinum`。新集成必须至少达到 `bronze`。值 `internal`、`legacy`、`custom` 和 `no_score` 保留给特殊情况。

### disabled

阻止集成加载的简短原因，例如 `"Library is broken with the latest firmware"`。Home Assistant 会记录该原因。

### preview_features

集成提供的 Labs 预览功能：在成为集成的常规部分之前，由用户自行开启的实验性功能。每个键是一个功能的 slug，并可选地带有用于反馈、更多信息和报告问题的链接。参见 [Labs](https://www.hasscn.top/contributors/core/development/labs/) 了解完整工作流程。

```json
{
  "preview_features": {
    "my_preview_feature": {
      "feedback_url": "https://community.home-assistant.io/t/12345",
      "learn_more_url": "https://www.home-assistant.io/integrations/example",
      "report_issue_url": "https://github.com/home-assistant/core/issues"
    }
  }
}
```

## 仅限自定义集成

这些键只在自定义集成中有效：

- `version`：必需。[AwesomeVersion](https://github.com/ludeeus/awesomeversion) 能够理解的版本，例如 `"1.2.0"`（SemVer）或 `"2026.10.1"`（CalVer）。
- `issue_tracker`：用户报告问题的 URL。核心中的集成省略它，Home Assistant 会链接到核心仓库。
- `import_executor`：Home Assistant 在 executor 中导入集成，这样缓慢的导入不会阻塞[事件循环](https://www.hasscn.top/contributors/glossary/event-loop/)。只有当你的集成必须在事件循环中导入时，才将其设为 `false`。

## 发现

这些键告诉 Home Assistant 如何识别你的设备，并在发现设备时启动你的配置流程。这些值必须遵循一些规则（有些要求小写，有些要求大写），hassfest 会检查它们。[发现](https://www.hasscn.top/contributors/core/integrations/discovery/)解释了接下来会发生什么。

### bluetooth

一组匹配器。当设备匹配至少一个匹配器的每一个键时，即视为匹配。

| 键 | 匹配 |
| --- | --- |
| `local_name` | 广播的名称。支持通配符，但不支持在前三个字符中使用。 |
| `service_uuid` | 128 位服务 UUID，小写 |
| `service_data_uuid` | 128 位服务数据 UUID，小写 |
| `manufacturer_id` | 制造商 ID，整数 |
| `manufacturer_data_start` | 制造商数据的前几个字节，为 0 到 255 的整数列表 |
| `connectable` | 如果设备只需要广播，设为 `false`。默认为 `true`。 |

```json
{
  "bluetooth": [
    { "local_name": "Prodigio_*" },
    { "manufacturer_id": 76, "manufacturer_data_start": [6] }
  ]
}
```

要匹配 16 位 UUID，将它转换为 128 位：用该 UUID 替换 `00000000-0000-1000-8000-00805f9b34fb` 的第三和第四个字节。16 位 UUID `0xfd3d` 会变成 `0000fd3d-0000-1000-8000-00805f9b34fb`。

### zeroconf

一组 mDNS 服务类型。每一项要么是字符串，要么是带有 `type` 和过滤器的对象。对 `_http._tcp.local.` 这样的通用类型使用过滤器，这样你就不会收到网络上的每一个 Web 服务器。

```json
{
  "zeroconf": [
    "_googlecast._tcp.local.",
    { "type": "_http._tcp.local.", "name": "example*" },
    {
      "type": "_axis-video._tcp.local.",
      "properties": { "macaddress": "00408c*" }
    }
  ]
}
```

对 `name` 的过滤器以及在 `properties` 中的过滤器必须小写，并且可以使用通配符。位于条目顶层的 `macaddress`、`model` 和 `manufacturer` 过滤器已弃用：请改用 `properties`。

### ssdp

一组针对 SSDP 头 `st`、`usn`、`ext` 和 `server`（小写）以及 UPnP 设备描述字段（例如 `manufacturer` 或 `deviceType`）的匹配器。当设备匹配至少一个匹配器的每一个键时，即视为匹配。

```json
{
  "ssdp": [
    {
      "st": "roku:ecp",
      "manufacturer": "Roku",
      "deviceType": "urn:roku-com:device:player:1-0"
    }
  ]
}
```

### homekit

HomeKit 设备的型号名称。当设备的完整型号名称，或其第一个词（到空格或连字符为止）在列表中时，即视为匹配。型号也可以是带通配符的模式，例如 `LIFX*`。你不需要实现 HomeKit 协议：你可以用任何你喜欢的方式与设备通信。一旦你的集成匹配了某个型号，未与 HomeKit 配对的设备的发现信息就不再发送给监听 HomeKit zeroconf 类型的集成。

```json
{
  "homekit": {
    "models": ["LIFX"]
  }
}
```

### lorawan

一组 LoRaWAN 匹配器。每个匹配器是一个栈（例如 `"chirpstack"` 或 `"tts"`）与网络服务器为你的厂商使用的品牌 ID（字符串或整数）组成的配对。你的集成需要将 `config_flow` 设为 `true`，并在其 `dependencies` 中包含 `lorawan`。

```json
{
  "config_flow": true,
  "dependencies": ["lorawan"],
  "lorawan": [["chirpstack", 744], ["tts", "sensecap"]]
}
```

匹配其中一个配对的设备会启动你配置流程的 `integration_discovery` 步骤。匹配器只负责选择你的集成：由你的库决定它支持哪些型号。参见 [LoRaWAN 设备](https://www.hasscn.top/contributors/core/internals/lorawan/)。

### mqtt

一组用于发现而订阅的 MQTT 主题。同时要在 `dependencies`（或 `after_dependencies`）中添加 `mqtt`。

```json
{
  "mqtt": ["tasmota/discovery/#"]
}
```

在你的集成自行订阅主题之前，请使用 `await mqtt.async_wait_for_mqtt_client(hass)` 等待 MQTT 客户端。它会在 MQTT 正在设置时等待，并在客户端可用时返回 `True`，或者在 MQTT 未设置或未能及时可用时返回 `False`。

### dhcp

一组针对 DHCP 流量的匹配器。`hostname` 必须小写，`macaddress`（MAC 地址的第一部分，不含冒号）必须大写并包含通配符。匹配使用 [Unix 文件名模式](https://docs.python.org/3/library/fnmatch.html)。

```json
{
  "dhcp": [
    { "hostname": "rachio-*", "macaddress": "009D6B*" },
    { "hostname": "[dp]achio-*", "macaddress": "009D6B*" },
    { "registered_devices": true }
  ]
}
```

带有 `"registered_devices": true` 的匹配器会匹配你的集成已在[设备注册表](https://www.hasscn.top/contributors/core/integrations/device-registry/)中通过 MAC 地址连接注册的设备。当主机名或 MAC 前缀匹配过于宽泛时，用它来了解已知设备的新 IP 地址。

当你的设备支持 `zeroconf` 或 `ssdp` 时，优先使用它们。它们通常能提供比 DHCP 更好的体验。

### usb

一组针对 USB 设备的匹配器：`vid` 和 `pid`（大写），以及 `serial_number`、`manufacturer` 和 `description`（小写，允许通配符）。[Debian wiki](https://wiki.debian.org/HowToIdentifyADevice/USB) 说明了如何找到这些值。`known_devices` 是匹配器覆盖的产品名称列表。它不用于匹配。

```json
{
  "usb": [
    { "vid": "10C4", "pid": "EA60", "description": "*zigbee*" }
  ]
}
```

> [!WARNING]
> 有些 VID 和 PID 组合被许多不相关的设备使用。VID `10C4` 搭配 PID `EA60` 是任意 Silicon Labs CP2102 USB 转串口芯片。请同时匹配 `description` 或其他值，否则用户会收到并不属于你的设备的发现消息。

## 虚拟集成

有些产品与并非以其命名的集成配合工作。August Bluetooth 锁与 Yale Access Bluetooth 集成配合工作，而有些产品只使用诸如 Z-Wave 之类的标准。虚拟集成帮助用户找到正确的集成：它只是一个清单，没有任何代码，并且只有核心中的集成才能提供。

虚拟集成有 `domain`、`name`、`"integration_type": "virtual"`，以及以下两个键之一：

- `supported_by`：支持该产品的集成的 domain。
- `iot_standards`：产品使用的标准列表：`homekit`、`zigbee` 或 `zwave`。

```json
{
  "domain": "august_ble",
  "name": "August Bluetooth",
  "integration_type": "virtual",
  "supported_by": "yalexs_ble"
}
```

用户在添加集成时能找到该产品，Home Assistant 会把他们引导到正确的配置流程。该产品还会在 [home-assistant.io](https://www.home-assistant.io/) 上获得一个生成的页面。请将产品的 logo 添加到[品牌仓库](https://www.hasscn.top/contributors/core/integrations/brands/)。

> [!TIP]
> 如果某个品牌生产使用诸如 Zigbee 之类标准的产品，请改为在[品牌](https://www.hasscn.top/contributors/core/integrations/brands/#brand-files)上设置 IoT 标准。只有当虚拟集成不会让用户困惑时才使用它。

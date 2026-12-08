# 集成连接性

> Home Assistant 如何访问集成的设备或服务，以及在 manifest 中要列出的值。

Source: https://www.hasscn.top/contributors/core/integrations/connectivity/

集成连接性说明 Home Assistant 如何访问集成的设备或服务，例如 Zigbee、Bluetooth 或云端。集成会在其 [manifest](https://www.hasscn.top/contributors/core/integrations/manifest/#connectivity) 的 `connectivity` 键中列出它。该键是可选的，核心中的集成和自定义集成皆如此。核心中集成的文档页面会显示它，Marketplace 允许人们据此筛选自定义集成。

## 如何选择

- 列出集成能够访问其设备或服务的所有方式。devolo Home Control 登录 devolo 云端并控制 Z-Wave 设备，因此它列出 `cloud` 和 `zwave`。
- 使用协议，而不是其底层的射频或网络。Thread 和 Wi-Fi 绝不是值：使用 Thread 的 Matter 设备是 `matter`，而 ZHA 是 `zigbee`。
- 对于桥接器，使用其后方设备的协议：Philips Hue 是 `zigbee`。
- 核心中的集成会为辅助元素（helper）以及仅计算其结果的集成省略该键。

## 所有值

- `bluetooth`: Bluetooth. Bluetooth devices, through a Bluetooth adapter or proxy.
- `cloud`: Cloud. Services on the internet, like a manufacturer's cloud.
- `dali`: DALI. DALI lighting control devices.
- `dect`: DECT. DECT ULE devices, like those connected to a FRITZ!Box.
- `enocean`: EnOcean. Battery-free EnOcean radio devices.
- `esphome`: ESPHome. Devices running ESPHome, using its native API.
- `homekit`: HomeKit. Devices that use Apple's HomeKit protocol, over Wi-Fi, Thread or Bluetooth.
- `host`: This machine. The machine Home Assistant runs on, like its CPU, disks and files.
- `infrared`: Infrared. Devices controlled with infrared signals, like TVs and air conditioners.
- `insteon`: Insteon. Insteon devices, through an Insteon hub or modem.
- `knx`: KNX. KNX building automation devices.
- `lorawan`: LoRaWAN. Long-range, low-power sensors on a LoRaWAN network.
- `matter`: Matter. Matter devices, over Thread, Wi-Fi or Ethernet.
- `modbus`: Modbus. Devices that use Modbus, over a serial line or the network.
- `mqtt`: MQTT. Devices and services that talk through an MQTT broker.
- `network`: Local network. Devices and services on your network, using their own or a standard protocol over IP.
- `onewire`: 1-Wire. 1-Wire sensors, like temperature sensors.
- `rf`: Radio frequency. Devices controlled with sub-GHz radio signals, like 433 MHz remotes and sensors.
- `serial`: Serial. Devices connected with a serial or USB cable.
- `x10`: X10. X10 powerline and radio devices.
- `zigbee`: Zigbee. Zigbee devices, through a Zigbee radio or a bridge.
- `zwave`: Z-Wave. Z-Wave devices, through a Z-Wave radio or a bridge.

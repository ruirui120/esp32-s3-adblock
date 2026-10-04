# ESP32-S3 N16R8 移植说明

此项目基于 [M-Abozaid/esp32-c3-adblock](https://github.com/M-Abozaid/esp32-c3-adblock)，
保留 MIT 许可证和上游历史。移植基线为 `19473839c27d10f666406a3ae62df97b7b155273`。

## 已验证的硬件与构建配置

- ESP32-S3 v0.2，16MB Quad Flash，芯片内置 8MB PSRAM。
- 原生 USB Serial/JTAG；开启 USB CDC 输出，保留 USB 上传与监视能力。
- PlatformIO Core 6.2.0；Espressif32 6.12.0；Arduino 2.0.17。
- S3 配置基于 `esp32-s3-devkitc-1`，覆写 Flash 容量为 16MB。
- 首次实现不使用 PSRAM；8MB PSRAM 的运行时访问未测试。
- 使用 2.4GHz Wi-Fi。程序只读取 BOOT/GPIO0，不驱动外接 LED 或电路。

## 移植改动

`platformio.ini` 新增独立的 `s3` 环境并作为默认目标，保留 C3 和普通 ESP32 环境。
`partitions_s3_16mb.csv` 提供两个 2MB OTA 槽和 LittleFS。
`src/main.cpp` 增加实际芯片、Flash 和 PSRAM 容量的启动输出。
广告过滤、网页、配网与名单格式沿用上游实现。
上游 C3 专用的网页刷机安装器和预编译镜像不包含在此移植版的当前文件中；
请使用下面的 S3 构建流程，不要下载 C3 固件刷到 S3。

| 分区 | 偏移 | 长度 |
|---|---|---|
| nvs | `0x9000` | `0x5000` |
| otadata | `0xe000` | `0x2000` |
| app0 | `0x10000` | `0x200000` |
| app1 | `0x210000` | `0x200000` |
| LittleFS（标签 spiffs） | `0x410000` | `0xbf0000` |

## 构建与刷写

安装 Python 和 PlatformIO。Windows 下建议将项目与 PlatformIO 工具放在较短路径，
避免 ESP32 编译参数超过 Windows 的命令长度限制。

在项目根目录执行（Windows 可用 `Copy-Item` 代替 `cp`）：

```sh
cp src/secrets.example.h src/secrets.h
```

修改 `src/secrets.h`：

- 为 `WEB_PASS` 和 `OTA_PASS` 分别设置非默认密码。
- 若希望通过设备网页配网，令 `WIFI_SSID` 和 `WIFI_PASS` 为空字符串。
- `src/secrets.h` 已被 Git 忽略，不要提交它。

```sh
python tools/build_blocklist.py data/blocklist.bin
pio run -e s3
pio run -e s3 -t buildfs
pio run -e s3 -t upload --upload-port PORT
pio run -e s3 -t uploadfs --upload-port PORT
pio device monitor --port PORT --baud 115200
```

把 `PORT` 替换为真实端口，例如 Windows 的 `COM4`。
刷写会覆盖当前固件；如需保留旧程序，先独立备份。
其他 USB 连接方式可能需要调整 CDC 标志；此配置实测的是原生 USB Serial/JTAG。

## 配网与单设备使用

无 Wi-Fi 配置时，板子启动 `C3-AdBlock-XXXX` 热点，配网页为 `http://192.168.4.1`。
名称保留上游 C3 字样，运行目标是 S3。
输入 2.4GHz Wi-Fi 信息，重启后从串口日志读取局域网 IP。
管理页为 `http://DEVICE_IP`；mDNS 名称仍是 `c3adblock.local`，未单独验证。

先对单台设备设置 DNS，不需要修改路由器。使用板子作为唯一 DNS，
否则客户端可能改用其他 DNS 而绕过过滤。
Android 若必须选择静态 IP 才能设置 DNS，应记录原网络设置。
结束实验或板子停止供电时，恢复 DHCP/自动 DNS。
长期使用时，应为板子的 DHCP 地址设置保留；该操作需由使用者决定。

Windows 可直接指定板子验证：

```powershell
Resolve-DnsName github.com -Server DEVICE_IP -Type A -DnsOnly
Resolve-DnsName doubleclick.net -Server DEVICE_IP -Type A -DnsOnly
```

如果电脑有 DNS 代理、VPN 或浏览器加密 DNS，应确认测试请求确实经过板子。
Wi-Fi 密码、设备地址、MAC、本机日志及含管理密码的编译固件均不随仓库发布。

## 实机验证结果

2026-10-04 已完成：

- 固件和 LittleFS 构建成功；实际刷入并通过 esptool 写入哈希校验。
- 启动识别 16MB Flash，加载 100,613 条 40-bit 哈希；初始名单 503,065 字节、无哈希碰撞。
- Wi-Fi 配网成功；重启后自动重连。
- 正常域名返回公网地址；名单域名 `doubleclick.net` 返回 `0.0.0.0`。
- 管理页 HTTP 200，DNS 请求同步增加客户端统计。
- 临时自定义拦截 `example.com` 生效，删除后恢复正常；测试规则已清理。
- 一台 Android 手机实际产生正常解析和拦截请求，并确认网页可以访问。

本次没有实际刷回旧程序，也没有验证固件 OTA、远程名单更新或所有 App 的广告效果。

## 能力边界

此程序按域名过滤。广告与正常内容共用域名、已缓存广告或加密 DNS/代理绕过时，
无法保证拦截；不会清理页面留下的空白广告位。
当前索引适合约一百万条以内的名单；不要按文件系统容量无上限扩充名单。
自定义规则支持添加/删除拦截，删除自定义规则并不能放行原始名单已有的域名。

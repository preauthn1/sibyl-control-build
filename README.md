# Sibyl Control
基于 Flutter 的非官方耳机控制器：共享 Android、Windows、Linux 界面，通过普通 BLE、QCC BLE 和 RTK RFCOMM 协议路径连接设备，并按产品配置开放控制能力。

![Sibyl Control：以 BLE / RFCOMM 连接耳机，围绕识别、配置和状态回报工作](readme/assets/hero.svg)

**先看边界：**当前版本为 `0.1.0+1`，属于初期实现，不是通用耳机兼容方案。本次只核对文档、源码和图示，未执行干净安装、应用构建或硬件互操作验证。仓库未提供根目录许可证文件；不要把公开源码视为已获再分发或商业使用许可，采用前请向权利人确认。

## 适合什么场景

适合希望研究耳机协议、查看原生 Flutter 控制界面，或为自己的**已确认型号**调试配置的个人开发者。它不是官方 SIBYL MUSIC 客户端的完整替代，也不适合期望“任意耳机连接即用”的用户。

- **界面共享，传输分开。**设备、声音、设置、日志四页复用一套 UI 和控制器；窄屏用底栏，宽度达到 900 时切换导航栏。
- **配置决定能力。**普通 BLE / QCC 路径包含电量、降噪（ANC）、游戏模式、均衡器（EQ）等操作；开关、按键映射、重命名等还受配置和协议限制，不会因连上蓝牙就全部开放。
- **未知不伪装成已知。**未上报的状态保持未知；编辑值是草稿，应用层确认（ACK）不等于设备最终状态。超时不会自动重试切换操作。
- **RTK 仍有缺口。**具备经典蓝牙 RFCOMM 传输和部分状态处理；完整能力协商、自定义 EQ 等未完成，不能据编码函数推断硬件已支持。

## 先做离线检查

在仓库根目录、已安装兼容 Flutter/Dart SDK 的环境下：

```sh
flutter pub get
dart tool/protocol_check.dart
```

第二条命令仅检查源码推导的合成协议向量、分帧与边界，不扫描或连接耳机。脚本成功时打印 `PASS: … offline protocol checks (synthetic fixtures only).`；这只是[脚本定义的成功格式](tool/protocol_check.dart)，**不是本次执行结果**。当前审查环境未找到可直接调用的 Dart，依赖安装与首例均未执行。

要只看界面，可在准备好 Linux 桌面开发环境后使用预览入口：

```sh
flutter run \
  -t tool/ui_preview.dart \
  -d linux
```

该入口使用 stub model，页面明确标为演示模式，数据不是来自蓝牙设备。本次未启动它；下方 SVG 是源码机制示意，不是应用截图。

## 环境与平台状态

[Dart 清单](pubspec.yaml)要求 SDK `>=3.8.0 <4.0.0`；Windows CI 固定 Flutter `3.35.4`，不代表所有新旧 SDK 都已验证。

- **Android**：需蓝牙适配器及运行时权限；Android 12+ 使用 SCAN/CONNECT，较旧系统涉及位置权限；构建需 Flutter Android 工具链。仓库记录 ARM64 预览构建及 Debug 签名，不是生产签名发布；本次未重建、未安装。
- **Linux**：需图形会话、BlueZ / 系统 D-Bus、蓝牙权限；RTK 未显式给信道时需 `sdptool`。仓库记录 x64 Release 构建及 Xvfb 启动，不等于真实蓝牙验证；本次未复跑。
- **Windows**：需 Windows 10+、BLE 适配器 / 驱动；本地构建需 Visual Studio C++ 桌面工具，打包使用 Inno Setup。较新仓库记录已有 CI 构建与安装包检查，但安装 / 卸载及硬件运行仍未验证；本次未复核远端产物。

历史结果见 [VERIFICATION.md](VERIFICATION.md)；其中较早“Windows 未构建”的描述已被后续 Windows 记录部分更新，不能混作同一轮验收结论。[Windows 工作流](.github/workflows/build-windows.yml)会重建 runner、恢复品牌资源、编译并打包，但工作流配置本身不是成功运行证明。本次没有触发 CI，也没有下载或发布产物。

## 从连接到控制

![耳机操作流程：识别并连接，载入匹配配置，再操作并以状态回报确认](readme/assets/workflow.svg)

先由用户发起扫描或手动选择协议并连接；随后读取或导入产品配置，再尝试已开放的功能。成功连接后控制器会查询状态，不能把“没有自动连接”理解为“连接后也绝不查询”。配置不匹配、能力未知或协议尚未实现的功能应保持不可用；最终结果以设备回报为准。

1. 在“设备”页选择正确协议。扫描得到的型号用于检查配置；手动地址连接无法独立证明型号，不能猜测或套用其他产品配置。
2. 可在断开时“导入 JSON”，或连接后点击“读取产品配置”。后者会请求原厂产品列表与控制面板服务，并非纯离线动作；服务当前可用性、匿名访问和实际产品覆盖范围均未验证。本次没有访问该服务。
3. 配置中的 ANC 模式、档位、EQ 频段 / 范围和按键能力必须与实际型号一致。这里不提供未经验证的通用预设。
4. 在“声音”或“设置”页显式操作，再观察设备状态与日志。不要用 ACK、草稿或一次超时判断设备是否已执行。

产品配置说明见 [CONFIG_V2.md](CONFIG_V2.md)，协议研究见 [lib/protocol/README.md](lib/protocol/README.md)。配置文档中的用户反馈只说明未指明型号的一次连接 / 电量读取报告，不构成独立硬件兼容认证。

## 源码架构与数据边界

![Sibyl Control 架构：共享 Flutter UI 通过控制器编排配置门控、状态快照和 BLE / RFCOMM 传输](readme/assets/architecture.svg)

主路径是共享 UI → `EarbudController` → 按协议选择传输。控制器将接收数据解析为 `UiSnapshot` 驱动四页界面；普通 BLE / QCC 使用 `universal_ble`，RTK 使用 RFCOMM。图中只展开核心控制路径，本地配置与按需在线配置读取在文字中另述。

| 入口 | 职责 |
| --- | --- |
| [lib/main.dart](lib/main.dart) | 加载本地配置并启动真实应用；启动过程不主动扫描 / 连接 |
| [lib/controller.dart](lib/controller.dart) | 连接生命周期、状态快照、能力门控、操作排队与日志 |
| [lib/protocol/protocol.dart](lib/protocol/protocol.dart) / [rtk_session.dart](lib/protocol/rtk_session.dart) | 协议编码、流解析与 RTK 会话能力 |
| [lib/transport/](lib/transport/) | BLE 特征处理及 Android / Windows / Linux RFCOMM 实现 |
| [lib/config/product_config.dart](lib/config/product_config.dart) | 按型号读取并转换原厂配置，不自动猜测回退产品 |
| [tool/ui_preview.dart](tool/ui_preview.dart) | 不接硬件的 UI 演示入口 |

产品配置通过 `shared_preferences` 保存在本地，不做云同步；“读取产品配置”仍是显式联网功能。日志只在内存中保留有界记录。应用没有提供 OTA、恢复出厂或清除配对入口；这不等于协议研究已经覆盖所有风险。

## 归属与采用限制

上游项目为 [preauthn1/sibyl-control-build](https://github.com/preauthn1/sibyl-control-build)。本项目是依据用户提供的 SIBYL MUSIC 1.26 APK 静态研究形成的非官方实现，不代表原厂授权、背书或完整兼容承诺。现有品牌资源与源码证据目录保持原样，相关第三方名称、标识及权利仍归各自权利人所有。

当前仓库没有可链接的根目录 LICENSE / COPYING 文件，因此无法确认开源许可及再分发条件；不要自行补写 MIT 或其他许可证。个人试用也不自动消除原厂软件、品牌或协议研究的权利限制。正式采用前需自行确认许可、具体设备兼容性与发布包来源。

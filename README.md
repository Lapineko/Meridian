<p align="center">
  <a href="https://github.com/Lapineko/Meridian">
    <img src="assets/meridian.png" alt="Meridian Logo" width="100" height="100">
  </a>
</p>

<h1 align="center">Meridian · 子午线</h1>

<p align="center">
  <strong>边界之外，自有方向。</strong><br>
  <em>Your place Your pace</em>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg?style=flat-square" alt="License: GPL-3.0-or-later"></a>
  <a href="https://github.com/Lapineko/Meridian/releases"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-0078D6?style=flat-square&amp;logo=windows" alt="Platform: Windows 10 / 11 x64"></a>
  <a href="docs/architecture.md"><img src="https://img.shields.io/badge/UI-C%2B%2B%2020%20%7C%20Win32%20%2B%20GDI%2B-25513E?style=flat-square&amp;logo=cplusplus" alt="UI: C++20, Win32, GDI+"></a>
  <a href="docs/verification.md"><img src="https://img.shields.io/badge/iOS-17.4%2B-black?style=flat-square&amp;logo=apple" alt="iOS: 17.4 or later"></a>
  <a href="SECURITY.md"><img src="https://img.shields.io/badge/Privacy-Local--First%20%7C%20Zero--Telemetry-brightgreen?style=flat-square" alt="Privacy: local-first, zero telemetry"></a>
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="docs/i18n/zh-TW.md">正體中文</a> · <a href="docs/i18n/en.md">English</a> · <a href="docs/i18n/fr.md">Français</a> · <a href="docs/i18n/de.md">Deutsch</a> · <a href="docs/i18n/ja.md">日本語</a> · <a href="docs/i18n/es.md">Español</a> · <a href="docs/i18n/ko.md">한국어</a>
</p>

---

<p align="center">
  <img src="docs/screenshot.png" alt="Meridian 主界面" width="850">
</p>

## 简介

**Meridian（子午线）** 是一款面向移动应用开发者与测试人员的 iOS 地理位置模拟调试工具，运行于 Windows 桌面端。它基于 Apple 官方 DVT（Developer Tools）调试协议，通过 USB 连接将指定的 WGS 84 坐标作为模拟位置下发给 iPhone 或 iPad，用于调试应用在不同地理区域下的 LBS 行为、地图展示与时区逻辑。

前端使用 **C++20 + Win32 + GDI+** 原生绘制，不依赖 Electron、Qt 或 WebView2 等运行库；设备通信由冻结为独立进程的 Python 引擎完成，固定采用 `pymobiledevice3 11.12.5`。界面自绘矢量世界地图（Natural Earth 数据）并内置 9 个 Apple 地标预设；界面语言支持简体中文、繁體中文与 English，可跟随系统自动切换。

> 本项目为独立开源工具，与 Apple Inc. 无任何官方关联。

## 核心特性

- **原生轻量**：C++20 / Win32 / GDI+ 自绘界面，静态链接 GCC 运行时，无第三方 UI 运行时依赖。
- **自绘矢量地图**：内置 Natural Earth 1:110m 陆地数据，点击地图即可选点；坐标采用 WGS 84。
- **地标预设**：内置 9 个全球 Apple 地标预设（见下方“预设地标”一节），也可手动输入任意经纬度。
- **标准调试接口**：基于 pymobiledevice3 的 RSD / DVT 通道调用系统的位置模拟（Location Simulation）调试接口，属于标准开发者调试能力。
- **开发者模式引导**：可检测设备的开发者模式状态，并可向设备发送开启请求（最终确认需在设备端完成）。
- **会话级恢复**：结束会话或关闭窗口时主动清除模拟定位；恢复未获设备确认时界面持续警告，不会假报成功。
- **隐私优先**：零遥测、无日志上传；设备标识符不跨越进程边界，界面仅以随机临时令牌与引擎交互。
- **多语言界面**：简体中文 / 繁體中文 / English，跟随 Windows 显示语言自动选择，也可手动切换。

## 界面一览

| 定位工作台 | 连接指南 | 关于与隐私 |
| :---: | :---: | :---: |
| ![定位工作台](docs/screenshot.png) | ![连接指南](docs/guide.png) | ![关于与隐私](docs/privacy.png) |

## 快速开始

### 环境准备

- **操作系统**：Windows 10 或 Windows 11（x64）。
- **驱动环境**：安装官方 [Apple Devices（Apple 设备）](https://apps.microsoft.com/detail/9np83lwlpz9k) 应用或最新版 iTunes，以获得 Apple 移动设备 USB 驱动。
- **连接线材**：使用支持数据传输的 USB 数据线（原厂或 MFi 认证）。

### 操作步骤

1. 从本仓库 [Releases](https://github.com/Lapineko/Meridian/releases) 页面下载 `Meridian-0.1.0-windows-x64.zip`。
2. 将压缩包**完整解压**到任意目录，保持 `Meridian.exe` 与 `engine/`、`data/`、`assets/` 等文件夹的相对位置不变。
3. 双击运行 `Meridian.exe`（界面语言跟随系统，也可点击顶部标签栏左侧的语言按钮切换）。
4. 用 USB 数据线将 iPhone 连接到电脑，解锁手机并在弹出提示中点选**“信任此电脑”**。
5. 确认设备已开启“开发者模式”（见下方“开发者模式说明”一节），点击**「扫描设备」**。
6. 在下拉列表中选取设备，然后点击地标预设、点击**「阁下在此」**获取当前网络的大致坐标，或直接输入 WGS 84 经纬度，最后点击**「开始定位」**。
7. 打开 iPhone 自带的“地图”应用，查看位置变化。
8. 结束使用时点击**「恢复真实定位 · 阁下在此」**，并在手机地图中确认已恢复。

## 开发者模式说明

位置模拟能力要求设备处于“开发者模式”。在 Windows 上可通过以下方式启用：

**方式一：在手机上手动开启（推荐）**

前往 iPhone「设置 → 隐私与安全性 → 开发者模式」手动开启，按系统提示重启确认。

**方式二：由本软件发送开启请求**

软件可通过 AMFI 服务向所选设备发送开发者模式开启请求，设备随后重启，最终确认仍需在手机屏幕上完成。

> [!IMPORTANT]
> 受 iOS 安全机制限制，设备设有锁屏密码时该请求会被系统拒绝（软件会显示相应错误）。如需使用此方式，请先在手机「设置 → 面容 ID 与密码」中自行暂时关闭锁屏密码（Face ID 亦会随之暂时停用）。**本软件不会读取、记录或保存您的密码。** 请求发送后 iPhone 会自动重启，请在手机屏幕上确认“开启开发者模式”，完成后**请立即重新设置锁屏密码与 Face ID**。已开启开发者模式的设备无需关闭密码。

## 使用边界与兼容性说明

- **工作原理**：本工具通过标准 DVT 协议调用系统的位置模拟接口，修改设备上报的模拟 GPS 坐标。接口调用成功仅表示协议流程完成，**不代表已独立验证设备的实际定位结果**。
- **系统版本**：源码强制要求 **iOS 17.4 及以上**（更低版本会被明确拒绝）。更高版本的可用性取决于 `pymobiledevice3 11.12.5` 及对应个性化开发者镜像（DDI）的支持情况；首次连接时可能需要联网下载与当前 iOS 版本匹配的镜像。
- **验证状态**：单元测试使用模拟设备，覆盖坐标校验、匿名设备发现、会话恢复、断连检测等逻辑；**项目尚未在真机上验证实际 GPS 行为与最新 iOS 版本的兼容性**，详见 [docs/verification.md](docs/verification.md)。本文档不构成任何兼容性或成功保证。
- **区域服务限制**：模拟 GPS 坐标**不会、也不承诺解锁任何受地区限制的系统服务**（如 Apple Intelligence）。此类功能的可用性取决于设备芯片、系统版本、系统语言、Siri 设置及 Apple 服务器端策略。依据 [Apple 官方说明](https://support.apple.com/zh-cn/121115)，在中国大陆购买的 iPhone 机型上，Apple Intelligence 等部分功能不可用；本工具**不修改 Apple 账户地区、不篡改硬件销售区域，也无法突破系统级或服务器端鉴权**。
- **位置恢复**：正常关闭窗口或点击「恢复真实定位」时，程序会主动清除模拟状态。若发生异常断开、崩溃或强制终止，恢复可能未生效——此时界面会持续警告，请重新连接后点击恢复，或直接重启 iPhone（重启可重置模拟定位）。
- **Apple Watch**：配对的 Apple Watch 等配件理论上可能同步受到影响，但作者尚未持有相关设备进行实机验证，也未编写 Watch 专用指令；相关适配欢迎社区贡献。

## 预设地标

预设定义于 [`data/presets.json`](data/presets.json)，坐标来源为 Apple 官方公开页面（零售店页面的结构化数据；Apple Park 为园区近似中心点）。预设仅用于快速选取代表性位置，协议层面所有坐标效果等同；精确选点请直接输入 WGS 84 数值。

| 地区 | 地标 | 纬度 | 经度 |
| :--- | :--- | ---: | ---: |
| 美国 | Apple Park 总部园区 | 37.334643 | -122.008972 |
| 美国 | Apple Park Visitor Center | 37.332890 | -122.005200 |
| 中国香港 | Apple ifc mall | 22.284630 | 114.159172 |
| 日本 | Apple Marunouchi | 35.680176 | 139.763855 |
| 英国 | Apple Regent Street | 51.514240 | -0.142140 |
| 德国 | Apple Kurfürstendamm | 52.503630 | 13.328650 |
| 法国 | Apple Champs-Élysées | 48.872217 | 2.301233 |
| 新加坡 | Apple Marina Bay Sands | 1.283286 | 103.857547 |
| 澳大利亚 | Apple Sydney | -33.868890 | 151.206780 |

## 隐私与网络透明度

- **零遥测，本地优先**：不记录设备名称、序列号、UDID、位置轨迹或崩溃日志；不设后台常驻、账户系统或任何数据上报机制。
- **进程间隔离**：设备标识符仅在后台引擎进程内使用，界面前端仅通过随机临时令牌交互，不落盘、不写入日志；第三方库的原始输出与异常文本均被丢弃。
- **网络行为透明**：
  - 所有位置修改均在您的电脑与本机设备之间的 USB 通道内完成。
  - 首次挂载个性化开发者镜像（DDI）时，可能需连接 Apple 官方服务器下载匹配的签名镜像。
  - 点击**「阁下在此」**时，程序会向公开 IP 地理位置服务（ipapi.co / ipwho.is）发起只读 HTTPS 查询，以填充大致参考坐标；该查询不传输任何设备硬件标识，也不记录定位日志。

## 技术架构

- **前端**：`src/main.cpp` — C++20 / Win32 / GDI+ 单窗口应用，自绘地图与控件，支持 DPI 缩放。
- **引擎**：`backend/bridge.py` — 通过 PyInstaller 冻结为 `engine/meridian-engine.exe`；与前端经由匿名管道传输 JSON Lines（stdin 命令 / stdout 事件），不经过 shell，不开放任何网络监听。
- **设备通道**：USB 发现 → 配对与开发者模式检查 → 挂载个性化 DDI → UserspaceRsdTunnel → DVT LocationSimulation；会话期间每 2 秒检查 USB 连接状态；除 DDI 下载等个别步骤外，各步骤均有超时上限。
- 详细设计见 [docs/architecture.md](docs/architecture.md)。

## 从源码构建

### 1. 在 WSL 中交叉编译 C++ 前端

推荐在 Ubuntu 24.04（WSL 2）下使用 MinGW-w64 交叉编译：

```bash
sudo apt-get update
sudo apt-get install -y g++-mingw-w64-x86-64-posix cmake ninja-build
cd /mnt/c/path/to/meridian
bash scripts/build-wsl.sh
```

产物输出至 `.build/windows/Meridian.exe`，已静态链接 GCC 运行时。

### 2. 在 Windows 上冻结 Python 引擎并打包

在 Windows PowerShell（Python 3.12 x64）中依次执行：

```powershell
py -3.12 -m venv .build/venv
.build/venv/Scripts/python.exe -m pip install -r requirements-lock.txt pyinstaller==6.19.0
.build/venv/Scripts/python.exe -m unittest discover -s tests -v
./scripts/package.ps1 -Python .build/venv/Scripts/python.exe
```

`scripts/package.ps1` 会依次完成：全量单元测试 → 冻结引擎至 `release/Meridian/engine` → 引擎与前端自检（`--self-test`）→ 隐私与敏感信息审计 → 生成 `Meridian-0.1.0-windows-x64.zip`、源码包及 SHA256 校验清单，并执行便携包冒烟测试。CI 工作流见 [.github/workflows/build.yml](.github/workflows/build.yml)。

### 3. 命令行与自检工具

- `ios_location_tool.py`：可选的命令行前端，例如 `python ios_location_tool.py --preset 1`、`python ios_location_tool.py --lat 37.334643 --lon -122.008972` 或 `--clear`（需先安装 `requirements.txt` 中的依赖）。
- `diagnose_system.py`：输出 JSON 格式的依赖自检信息（操作系统、Python 与 pymobiledevice3 版本、坐标校验结果）。
- `Meridian.exe --self-test report.json`：运行原生界面自检；`Meridian.exe --render-preview out.png [页面 0-2] [语言 0-2]`：离屏渲染界面预览图。
- `engine/meridian-engine.exe --self-test`：冻结引擎的纯导入自检（不连接设备）。

## 参与贡献

欢迎改进兼容性、辅助功能、地图交互与文案，约定见 [CONTRIBUTING.md](CONTRIBUTING.md)。要点：

- 后台 stdout 只允许匿名 JSON 事件，不要添加原始异常、UDID、设备名或完整命令日志。
- 不要把「命令已发送」写成「物理位置已验证」；恢复失败必须在界面上可见。
- 修改设备逻辑后运行 `python -m unittest discover -s tests -v`。
- 问题报告只包含 iOS 版本、机型类别、应用版本、匿名错误码与复现步骤；请勿提交配对记录、Apple ID、序列号或个人定位信息（见 [SECURITY.md](SECURITY.md)）。

## 免责声明与使用规范

> [!IMPORTANT]
> 本项目为开源的移动开发测试与技术研究工具。

1. **用途限制**：仅供移动应用开发者进行 LBS 场景调试、跨区域地图业务测试，以及底层通信协议的学术研究。
2. **禁止滥用**：不得将本软件用于任何违反法律法规、侵犯第三方合法权益或破坏公平竞争的行为，包括但不限于：
   - 网约车、货运、即时配送等平台的虚假接单、抢单与调度欺诈；
   - 企事业单位移动考勤软件的虚假定位与打卡欺诈；
   - 破坏网络游戏公平性的外挂、作弊或刷取利益行为；
   - 规避监管政策或违反第三方服务条款（ToS）的行为。
3. **责任豁免**：项目作者与贡献者不对任何个人或组织因直接或间接使用、传播本软件所导致的法律纠纷、行政处罚、账号封禁、数据损失或硬件故障承担责任。下载、克隆、编译或运行本软件，即视为您已阅读、理解并同意遵守本规范。

## 许可证与致谢

- 本项目采用 **[GPL-3.0-or-later](LICENSE)** 许可协议开源。
- 设备通信协议基于 [pymobiledevice3](https://github.com/doronz88/pymobiledevice3) 11.12.5（GPL-3.0-or-later）。
- JSON 解析使用 [nlohmann/json](https://github.com/nlohmann/json) 3.12.0（MIT，源码内置于 `third_party/`）。
- 地图数据使用 [Natural Earth](https://www.naturalearthdata.com/) 1:110m 陆地数据（公有领域）。
- 其余第三方依赖及许可证全文见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 与发布包内的 `licenses/` 目录。
- 本项目为独立开源工具，与 Apple Inc. 无任何官方关联或商业隶属。

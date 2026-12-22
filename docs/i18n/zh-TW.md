<p align="center">
  <a href="https://github.com/Lapineko/Meridian">
    <img src="../../assets/meridian.png" alt="Meridian Logo" width="100" height="100">
  </a>
</p>

<h1 align="center">Meridian · 子午線</h1>

<p align="center">
  <strong>邊界之外，自有方向。</strong><br>
  <em>Your place Your pace</em>
</p>

<p align="center">
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg?style=flat-square" alt="License: GPL-3.0-or-later"></a>
  <a href="https://github.com/Lapineko/Meridian/releases"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-0078D6?style=flat-square&amp;logo=windows" alt="Platform: Windows 10 / 11 x64"></a>
  <a href="../architecture.md"><img src="https://img.shields.io/badge/UI-C%2B%2B%2020%20%7C%20Win32%20%2B%20GDI%2B-25513E?style=flat-square&amp;logo=cplusplus" alt="UI: C++20, Win32, GDI+"></a>
  <a href="../verification.md"><img src="https://img.shields.io/badge/iOS-17.4%2B-black?style=flat-square&amp;logo=apple" alt="iOS: 17.4 or later"></a>
  <a href="../../SECURITY.md"><img src="https://img.shields.io/badge/Privacy-Local--First%20%7C%20Zero--Telemetry-brightgreen?style=flat-square" alt="Privacy: local-first, zero telemetry"></a>
</p>

<p align="center">
  <a href="../../README.md">简体中文</a> · <strong>正體中文</strong> · <a href="en.md">English</a> · <a href="fr.md">Français</a> · <a href="de.md">Deutsch</a> · <a href="ja.md">日本語</a> · <a href="es.md">Español</a> · <a href="ko.md">한국어</a>
</p>

---

<p align="center">
  <img src="../screenshot.png" alt="Meridian 主畫面" width="850">
</p>

## 簡介

**Meridian（子午線）** 是一款面向行動應用開發者與測試人員的 iOS 地理位置模擬除錯工具，執行於 Windows 桌面端。它基於 Apple 官方 DVT（Developer Tools）除錯協定，透過 USB 連線將指定的 WGS 84 座標作為模擬位置下發給 iPhone 或 iPad，用於除錯應用程式在不同地理區域下的 LBS 行為、地圖顯示與時區邏輯。

前端使用 **C++20 + Win32 + GDI+** 原生繪製，不依賴 Electron、Qt 或 WebView2 等執行環境；設備通訊由封裝為獨立處理程序的 Python 引擎完成，固定採用 `pymobiledevice3 11.12.5`。介面自繪向量世界地圖（Natural Earth 資料）並內建 9 個 Apple 地標預設；介面語言支援簡體中文、繁體中文與 English，可跟隨系統自動切換。

> 本專案為獨立開源工具，與 Apple Inc. 無任何官方關聯。

## 核心特性

- **原生輕量**：C++20 / Win32 / GDI+ 自繪介面，靜態連結 GCC 執行時期庫，無第三方 UI 執行環境依賴。
- **自繪向量地圖**：內建 Natural Earth 1:110m 陸地資料，點擊地圖即可選點；座標採用 WGS 84。
- **地標預設**：內建 9 個全球 Apple 地標預設（見下方「預設地標」一節），也可手動輸入任意經緯度。
- **標準除錯介面**：基於 pymobiledevice3 的 RSD / DVT 通道呼叫系統的位置模擬（Location Simulation）除錯介面，屬於標準開發者除錯能力。
- **開發者模式引導**：可偵測設備的開發者模式狀態，並可向設備發送開啟請求（最終確認需在設備端完成）。
- **工作階段層級還原**：結束工作階段或關閉視窗時主動清除模擬定位；還原未獲設備確認時介面持續警告，不會假報成功。
- **隱私優先**：零遙測、無日誌上傳；設備識別碼不跨越處理程序邊界，介面僅以隨機臨時權杖與引擎互動。
- **多語言介面**：簡體中文 / 繁體中文 / English，跟隨 Windows 顯示語言自動選擇，也可手動切換。

## 介面一覽

| 定位工作台 | 連接指南 | 關於與私隱 |
| :---: | :---: | :---: |
| ![定位工作台](../screenshot.png) | ![連接指南](../guide.png) | ![關於與私隱](../privacy.png) |

## 快速上手

### 環境準備

- **作業系統**：Windows 10 或 Windows 11（x64）。
- **驅動程式環境**：安裝官方 [Apple Devices（Apple 裝置）](https://apps.microsoft.com/detail/9np83lwlpz9k) 應用程式或最新版 iTunes，以取得 Apple 行動裝置 USB 驅動程式。
- **連接線材**：使用支援資料傳輸的 USB 資料線（原廠或 MFi 認證）。

### 操作步驟

1. 從本倉庫 [Releases](https://github.com/Lapineko/Meridian/releases) 頁面下載 `Meridian-0.1.0-windows-x64.zip`。
2. 將壓縮包**完整解壓縮**到任意目錄，保持 `Meridian.exe` 與 `engine/`、`data/`、`assets/` 等資料夾的相對位置不變。
3. 按兩下執行 `Meridian.exe`（介面語言跟隨系統，也可點擊頂部標籤列左側的語言按鈕切換）。
4. 用 USB 資料線將 iPhone 連接到電腦，解鎖手機並在彈出提示中點選**「信任此電腦」**。
5. 確認設備已開啟「開發者模式」（見下方「開發者模式說明」一節），點擊**「掃描設備」**。
6. 在下拉式選單中選取設備，然後點擊地標預設、點擊**「閣下在此」**取得目前網路的大致座標，或直接輸入 WGS 84 經緯度，最後點擊**「開始定位」**。
7. 開啟 iPhone 內建的「地圖」App，查看位置變化。
8. 結束使用時點擊**「恢復真實定位 · 閣下在此」**，並在手機地圖中確認已恢復。

## 開發者模式說明

位置模擬能力要求設備處於「開發者模式」。在 Windows 上可透過以下方式啟用：

**方式一：在手機上手動開啟（建議）**

前往 iPhone「設定 → 私隱權與安全性 → 開發者模式」手動開啟，依系統提示重新開機確認。

**方式二：由本軟體發送開啟請求**

軟體可透過 AMFI 服務向所選設備發送開發者模式開啟請求，設備隨後重新開機，最終確認仍需在手機螢幕上完成。

> [!IMPORTANT]
> 受 iOS 安全機制限制，設備設有鎖定螢幕密碼時該請求會被系統拒絕（軟體會顯示對應錯誤）。如需使用此方式，請先在手機「設定 → Face ID 與密碼」中自行暫時關閉鎖定螢幕密碼（Face ID 亦會隨之暫時停用）。**本軟體不會讀取、記錄或保存您的密碼。** 請求發送後 iPhone 會自動重新開機，請在手機螢幕上確認「開啟開發者模式」，完成後**請立即重新設定鎖定螢幕密碼與 Face ID**。已開啟開發者模式的設備無需關閉密碼。

## 使用範圍與相容性說明

- **運作原理**：本工具透過標準 DVT 協定呼叫系統的位置模擬介面，修改設備回報的模擬 GPS 座標。介面呼叫成功僅表示協定流程完成，**不代表已獨立驗證設備的實際定位結果**。
- **系統版本**：原始碼強制要求 **iOS 17.4 及以上**（更低版本會被明確拒絕）。更高版本的可用性取決於 `pymobiledevice3 11.12.5` 及對應個人化開發者映像檔（DDI）的支援情況；首次連線時可能需要連網下載與目前 iOS 版本相符的映像檔。
- **驗證狀態**：單元測試使用模擬設備，涵蓋座標校驗、匿名設備探索、工作階段還原、斷線偵測等邏輯；**專案尚未在真機上驗證實際 GPS 行為與最新 iOS 版本的相容性**，詳見 [docs/verification.md](../verification.md)。本文檔不構成任何相容性或成功保證。
- **區域服務限制**：模擬 GPS 座標**不會、也不承諾解鎖任何受地區限制的系統服務**（如 Apple Intelligence）。此類功能的可用性取決於設備晶片、系統版本、系統語言、Siri 設定及 Apple 伺服器端策略。依據 [Apple 官方說明](https://support.apple.com/zh-tw/121115)，在中國大陸購買的 iPhone 機型上，Apple Intelligence 等部分功能無法使用；本工具**不修改 Apple 帳戶地區、不竄改硬體銷售區域，也無法突破系統級或伺服器端鑑權**。
- **位置還原**：正常關閉視窗或點擊「恢復真實定位」時，程式會主動清除模擬狀態。若發生異常斷線、當機或強制終止，還原可能未生效——此時介面會持續警告，請重新連線後點擊還原，或直接重新開機 iPhone（重新開機可重設模擬定位）。
- **Apple Watch**：配對的 Apple Watch 等配件理論上可能同步受到影響，但作者尚未持有相關設備進行實機驗證，也未編寫 Watch 專用指令；相關適配歡迎社群貢獻。

## 預設地標

預設定義於 [`data/presets.json`](../../data/presets.json)，座標來源為 Apple 官方公開頁面（零售店頁面的結構化資料；Apple Park 為園區近似中心點）。預設僅用於快速選取代表性位置，協定層面所有座標效果等同；精確選點請直接輸入 WGS 84 數值。

| 地區 | 地標 | 緯度 | 經度 |
| :--- | :--- | ---: | ---: |
| 美國 | Apple Park 總部園區 | 37.334643 | -122.008972 |
| 美國 | Apple Park Visitor Center | 37.332890 | -122.005200 |
| 香港 | Apple ifc mall | 22.284630 | 114.159172 |
| 日本 | Apple Marunouchi | 35.680176 | 139.763855 |
| 英國 | Apple Regent Street | 51.514240 | -0.142140 |
| 德國 | Apple Kurfürstendamm | 52.503630 | 13.328650 |
| 法國 | Apple Champs-Élysées | 48.872217 | 2.301233 |
| 新加坡 | Apple Marina Bay Sands | 1.283286 | 103.857547 |
| 澳洲 | Apple Sydney | -33.868890 | 151.206780 |

## 隱私權與網路透明度

- **零遙測，本地優先**：不記錄設備名稱、序號、UDID、位置軌跡或當機日誌；不設背景常駐、帳戶系統或任何資料上報機制。
- **處理程序間隔離**：設備識別碼僅在背景引擎處理程序內使用，介面前端僅透過隨機臨時權杖互動，不落地儲存、不寫入日誌；第三方函式庫的原始輸出與例外文字均被丟棄。
- **網路行為透明**：
  - 所有位置修改均在您的電腦與本機設備之間的 USB 通道內完成。
  - 首次掛載個人化開發者映像檔（DDI）時，可能需連線 Apple 官方伺服器下載相符的簽章映像檔。
  - 點擊**「閣下在此」**時，程式會向公開 IP 地理位置服務（ipapi.co / ipwho.is）發起唯讀 HTTPS 查詢，以填入大致參考座標；該查詢不傳輸任何設備硬體識別碼，也不記錄定位日誌。

## 技術架構

- **前端**：`src/main.cpp` — C++20 / Win32 / GDI+ 單視窗應用程式，自繪地圖與控制項，支援 DPI 縮放。
- **引擎**：`backend/bridge.py` — 透過 PyInstaller 封裝為 `engine/meridian-engine.exe`；與前端經由匿名管道傳輸 JSON Lines（stdin 命令 / stdout 事件），不經過 shell，不開啟任何網路監聽。
- **設備通道**：USB 探索 → 配對與開發者模式檢查 → 掛載個人化 DDI → UserspaceRsdTunnel → DVT LocationSimulation；工作階段期間每 2 秒檢查 USB 連線狀態；除 DDI 下載等個別步驟外，各步驟均有逾時上限。
- 詳細設計見 [docs/architecture.md](../architecture.md)。

## 從原始碼建置

### 1. 在 WSL 中交叉編譯 C++ 前端

建議在 Ubuntu 24.04（WSL 2）下使用 MinGW-w64 交叉編譯：

```bash
sudo apt-get update
sudo apt-get install -y g++-mingw-w64-x86-64-posix cmake ninja-build
cd /mnt/c/path/to/meridian
bash scripts/build-wsl.sh
```

產物輸出至 `.build/windows/Meridian.exe`，已靜態連結 GCC 執行時期庫。

### 2. 在 Windows 上封裝 Python 引擎並打包

在 Windows PowerShell（Python 3.12 x64）中依序執行：

```powershell
py -3.12 -m venv .build/venv
.build/venv/Scripts/python.exe -m pip install -r requirements-lock.txt pyinstaller==6.19.0
.build/venv/Scripts/python.exe -m unittest discover -s tests -v
./scripts/package.ps1 -Python .build/venv/Scripts/python.exe
```

`scripts/package.ps1` 會依序完成：全量單元測試 → 封裝引擎至 `release/Meridian/engine` → 引擎與前端自檢（`--self-test`）→ 隱私與敏感資訊稽核 → 產生 `Meridian-0.1.0-windows-x64.zip`、原始碼包及 SHA256 校驗清單，並執行可攜包冒煙測試。CI 工作流程見 [.github/workflows/build.yml](../../.github/workflows/build.yml)。

### 3. 命令列與自檢工具

- `ios_location_tool.py`：可選的命令列前端，例如 `python ios_location_tool.py --preset 1`、`python ios_location_tool.py --lat 37.334643 --lon -122.008972` 或 `--clear`（需先安裝 `requirements.txt` 中的依賴）。
- `diagnose_system.py`：輸出 JSON 格式的依賴自檢資訊（作業系統、Python 與 pymobiledevice3 版本、座標校驗結果）。
- `Meridian.exe --self-test report.json`：執行原生介面自檢；`Meridian.exe --render-preview out.png [頁面 0-2] [語言 0-2]`：離屏轉譯介面預覽圖。
- `engine/meridian-engine.exe --self-test`：封裝引擎的純匯入自檢（不連線設備）。

## 參與貢獻

歡迎改進相容性、無障礙功能、地圖互動與文案，約定見 [CONTRIBUTING.md](../../CONTRIBUTING.md)。要點：

- 背景 stdout 只允許匿名 JSON 事件，不要加入原始例外、UDID、設備名或完整命令日誌。
- 不要把「命令已發送」寫成「實體位置已驗證」；還原失敗必須在介面上可見。
- 修改設備邏輯後執行 `python -m unittest discover -s tests -v`。
- 問題報告只包含 iOS 版本、機型類別、應用程式版本、匿名錯誤碼與重現步驟；請勿提交配對記錄、Apple ID、序號或個人定位資訊（見 [SECURITY.md](../../SECURITY.md)）。

## 免責聲明與使用規範

> [!IMPORTANT]
> 本專案為開源的行動開發測試與技術研究工具。

1. **用途限制**：僅供行動應用開發者進行 LBS 情境除錯、跨區域地圖業務測試，以及底層通訊協定的學術研究。
2. **禁止濫用**：不得將本軟體用於任何違反法律法規、侵犯第三方合法權益或破壞公平競爭的行為，包括但不限於：
   - 網約車、貨運、即時配送等平台的虛假接單、搶單與調度欺詐；
   - 企業單位行動考勤軟體的虛假定位與打卡欺詐；
   - 破壞線上遊戲公平性的外掛、作弊或刷取利益行為；
   - 規避監管政策或違反第三方服務條款（ToS）的行為。
3. **責任豁免**：專案作者與貢獻者不對任何個人或組織因直接或間接使用、傳播本軟體所導致的法律糾紛、行政處罰、帳號封鎖、資料損失或硬體故障承擔責任。下載、複製、編譯或執行本軟體，即視為您已閱讀、理解並同意遵守本規範。

## 授權條款與致謝

- 本專案採用 **[GPL-3.0-or-later](../../LICENSE)** 授權條款開源。
- 設備通訊協定基於 [pymobiledevice3](https://github.com/doronz88/pymobiledevice3) 11.12.5（GPL-3.0-or-later）。
- JSON 解析使用 [nlohmann/json](https://github.com/nlohmann/json) 3.12.0（MIT，原始碼內建於 `third_party/`）。
- 地圖資料使用 [Natural Earth](https://www.naturalearthdata.com/) 1:110m 陸地資料（公有領域）。
- 其餘第三方依賴及授權條款全文見 [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md) 與發佈包內的 `licenses/` 目錄。
- 本專案為獨立開源工具，與 Apple Inc. 無任何官方關聯或商業隸屬。

<p align="center">
  <a href="https://github.com/Lapineko/Meridian">
    <img src="../../assets/meridian.png" alt="Meridian ロゴ" width="100" height="100">
  </a>
</p>

<h1 align="center">Meridian</h1>

<p align="center">
  <strong>境界の外に、自分の方角を。</strong><br>
  <em>Your place Your pace</em>
</p>

<p align="center">
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg?style=flat-square" alt="ライセンス: GPL-3.0-or-later"></a>
  <a href="https://github.com/Lapineko/Meridian/releases"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-0078D6?style=flat-square&amp;logo=windows" alt="プラットフォーム: Windows 10 / 11 x64"></a>
  <a href="../architecture.md"><img src="https://img.shields.io/badge/UI-C%2B%2B%2020%20%7C%20Win32%20%2B%20GDI%2B-25513E?style=flat-square&amp;logo=cplusplus" alt="UI: C++20, Win32, GDI+"></a>
  <a href="../verification.md"><img src="https://img.shields.io/badge/iOS-17.4%2B-black?style=flat-square&amp;logo=apple" alt="iOS: 17.4 以降"></a>
  <a href="../../SECURITY.md"><img src="https://img.shields.io/badge/Privacy-Local--First%20%7C%20Zero--Telemetry-brightgreen?style=flat-square" alt="プライバシー: ローカルファースト、テレメトリなし"></a>
</p>

<p align="center">
  <a href="../../README.md">简体中文</a> · <a href="zh-TW.md">正體中文</a> · <a href="en.md">English</a> · <a href="fr.md">Français</a> · <a href="de.md">Deutsch</a> · <strong>日本語</strong> · <a href="es.md">Español</a> · <a href="ko.md">한국어</a>
</p>

---

<p align="center">
  <img src="../screenshot.png" alt="Meridian メインウィンドウ" width="850">
</p>

## 概要

**Meridian** は、モバイルアプリの開発者およびテスター向けの iOS 位置情報シミュレーション・デバッグツールで、Windows デスクトップ上で動作します。Apple 公式の DVT（Developer Tools）デバッグプロトコルに基づき、USB 経由で指定した WGS 84 座標をシミュレーション位置として iPhone または iPad に送信し、地域ごとの LBS の挙動、地図表示、タイムゾーンのロジックをデバッグできます。

フロントエンドは **C++20 + Win32 + GDI+** でネイティブに描画され、Electron・Qt・WebView2 などのランタイムに依存しません。デバイスとの通信は、独立したプロセスに凍結された Python エンジンが担当し、`pymobiledevice3 11.12.5` に固定されています。UI は独自のベクター世界地図（Natural Earth データ）を描画し、9 件の Apple ランドマークのプリセットを内蔵しています。アプリの UI は簡体字中国語・繁体字中国語・英語で提供され（Windows の表示言語から自動判定）、本書で挙げるボタン名は英語 UI の表記に対応します。

> 本プロジェクトは独立したオープンソースツールであり、Apple Inc. とは一切の公式な関連がありません。

## 主な機能

- **ネイティブで軽量**：C++20 / Win32 / GDI+ による自前描画 UI。GCC ランタイムを静的リンクし、サードパーティの UI ランタイムは不要です。
- **独自描画のベクター地図**：Natural Earth 1:110m の陸地データを内蔵。地図をクリックすれば地点を選択できます。座標は WGS 84 を使用します。
- **ランドマークのプリセット**：世界 9 か所の Apple ランドマークを内蔵（下記「プリセット地点」を参照）。任意の緯度・経度を手動入力することもできます。
- **標準のデバッグインターフェース**：pymobiledevice3 の RSD / DVT チャネル経由で、システムの位置情報シミュレーション（Location Simulation）デバッグインターフェースを呼び出します。これは標準的な開発者向けデバッグ機能です。
- **デベロッパモードの案内**：デバイスのデベロッパモードの状態を検出でき、有効化リクエストをデバイスに送信することもできます（最終確認はデバイス側で行います）。
- **セッション単位の復元**：セッションの終了やウィンドウを閉じる操作で、シミュレーション位置を積極的にクリアします。デバイスから復元が確認されない場合は、成功を装わず UI に警告を表示し続けます。
- **プライバシー優先**：テレメトリゼロ、ログのアップロードなし。デバイス識別子はプロセス境界を越えず、UI はランダムな一時トークンだけでエンジンとやり取りします。
- **多言語 UI**：簡体字中国語 / 繁体字中国語 / 英語。Windows の表示言語に合わせて自動選択され、手動切り替えも可能です。

## 画面プレビュー

| ワークスペース | 接続ガイド | 情報とプライバシー |
| :---: | :---: | :---: |
| ![ワークスペース](../screenshot.png) | ![接続ガイド](../guide.png) | ![情報とプライバシー](../privacy.png) |

## クイックスタート

### 事前準備

- **オペレーティングシステム**：Windows 10 または Windows 11（x64）。
- **ドライバー**：公式の [Apple Devices](https://apps.microsoft.com/detail/9np83lwlpz9k) アプリ、または最新版の iTunes をインストールし、Apple Mobile Device の USB ドライバーを導入してください。
- **ケーブル**：データ転送に対応した USB ケーブル（純正または MFi 認証品）。

### 手順

1. このリポジトリの [Releases](https://github.com/Lapineko/Meridian/releases) ページから `Meridian-0.1.0-windows-x64.zip` をダウンロードします。
2. アーカイブを**完全に展開**し、`Meridian.exe` と `engine/`・`data/`・`assets/` フォルダーの相対位置を変えないよう、任意のフォルダーに配置します。
3. `Meridian.exe` をダブルクリックして起動します（UI 言語はシステムに追従します。上部のタブバーの左側にある言語ボタンで切り替えも可能です）。
4. USB ケーブルで iPhone を PC に接続し、ロックを解除して、表示されるダイアログで **「このコンピュータを信頼」** をタップします。
5. デバイスでデベロッパモードが有効になっていることを確認し（下記「デベロッパモード」を参照）、**「Scan Devices」** をクリックします。
6. ドロップダウンリストでデバイスを選択し、ランドマークのプリセットをクリックするか、**「You Are Here」** をクリックして現在のネットワークのおおよその座標を入力するか、WGS 84 座標を直接入力して、最後に **「Start Simulation」** をクリックします。
7. iPhone 標準の「マップ」アプリを開き、位置の変化を確認します。
8. 終了時は **「Restore Real Location」** をクリックし、スマートフォンのマップで元の位置に戻ったことを確認します。

## デベロッパモード

位置情報のシミュレーションには、デバイスがデベロッパモードである必要があります。Windows では、次のいずれかの方法で有効にできます。

**方法 1：スマートフォン側で手動で有効化（推奨）**

iPhone の **「設定 → プライバシーとセキュリティ → デベロッパモード」** を開いて手動でオンにし、システムの指示に従って再起動します。

**方法 2：本ソフトウェアから有効化リクエストを送信**

ソフトウェアは AMFI サービス経由で、選択したデバイスにデベロッパモードの有効化リクエストを送信できます。その後デバイスは再起動し、最終確認はスマートフォンの画面上で行います。

> [!IMPORTANT]
> iOS のセキュリティ機構により、ロック画面のパスコードが設定されている場合、このリクエストはシステムに拒否されます（ソフトウェアにエラーが表示されます）。この方法を使用する場合は、あらかじめスマートフォンの **「設定 → Face IDとパスコード」** でご自身でパスコードを一時的にオフにしてください（Face ID も一時的に無効になります）。**本ソフトウェアがパスコードを読み取る・記録する・保存することは一切ありません。** リクエスト送信後、iPhone は自動的に再起動します。スマートフォンの画面で「デベロッパモードをオンにする」を確認したら、**直ちにパスコードと Face ID を再設定してください**。すでにデベロッパモードが有効なデバイスでは、パスコードをオフにする必要はありません。

## 利用範囲と互換性について

- **動作原理**：本ツールは標準の DVT プロトコル経由でシステムの位置情報シミュレーションインターフェースを呼び出し、デバイスが報告するシミュレーション GPS 座標を変更します。インターフェースの呼び出しが成功したことはプロトコル処理が完了したことを意味するだけで、**デバイスの実際の位置が独立して検証されたことを意味するものではありません**。
- **システムバージョン**：ソースコードは **iOS 17.4 以降**を必須としています（それ以前のバージョンは明示的に拒否されます）。より新しいバージョンでの利用可否は、`pymobiledevice3 11.12.5` および対応するパーソナライズされた開発者向けディスクイメージ（DDI）のサポート状況に依存します。初回接続時は、現在の iOS バージョンに一致するイメージをネットワーク経由でダウンロードする場合があります。
- **検証状況**：ユニットテストはシミュレーションデバイスに対して実行され、座標の検証、匿名のデバイス検出、セッションの復元、接続断の検出などのロジックをカバーしています。**実際の GPS の挙動および最新 iOS バージョンとの互換性は、実機では未検証です**。詳細は [docs/verification.md](../verification.md) を参照してください。本書は互換性や成功を保証するものではありません。
- **地域サービスの制限**：GPS 座標のシミュレーションは、地域制限のあるシステムサービス（Apple Intelligence など）を**アンロックするものではなく、アンロックを約束するものでもありません**。こうした機能の利用可否は、デバイスのチップ、iOS のバージョン、システム言語、Siri の設定、Apple のサーバー側ポリシーなどによって決まります。[Apple の公式ドキュメント](https://support.apple.com/ja-jp/121115) によると、中国本土で購入した iPhone の機種では Apple Intelligence などの一部機能が利用できません。本ツールは **Apple アカウントの地域を変更せず、ハードウェアの販売地域を改ざんせず、システムレベルまたはサーバー側の認証を回避することもできません**。
- **位置の復元**：ウィンドウを正常に閉じるか「Restore Real Location」をクリックすると、プログラムはシミュレーション状態を積極的にクリアします。予期しない切断・クラッシュ・強制終了が発生した場合、復元が有効になっていない可能性があります。その場合 UI は警告を表示し続けるため、再接続して復元をクリックするか、iPhone を再起動してください（再起動でシミュレーション位置はリセットされます）。
- **Apple Watch**：ペアリングされた Apple Watch などのアクセサリは理論上同期して影響を受ける可能性がありますが、著者は実機検証用のそのようなデバイスを所有しておらず、Watch 専用の処理も実装していません。関連する対応はコミュニティからのコントリビューションを歓迎します。

## プリセット地点

プリセットは [`data/presets.json`](../../data/presets.json) で定義されており、座標の出典は Apple の公開ページです（小売店ページの構造化データ。Apple Park はキャンパスのおおよその中心点）。プリセットは代表的な地点をすばやく選ぶための便宜的なもので、プロトコル上はすべての座標の効果は等価です。正確な地点を選ぶには、WGS 84 の数値を直接入力してください。

| 地域 | 地点 | 緯度 | 経度 |
| :--- | :--- | ---: | ---: |
| アメリカ | Apple Park キャンパス | 37.334643 | -122.008972 |
| アメリカ | Apple Park Visitor Center | 37.332890 | -122.005200 |
| 香港 | Apple ifc mall | 22.284630 | 114.159172 |
| 日本 | Apple Marunouchi | 35.680176 | 139.763855 |
| イギリス | Apple Regent Street | 51.514240 | -0.142140 |
| ドイツ | Apple Kurfürstendamm | 52.503630 | 13.328650 |
| フランス | Apple Champs-Élysées | 48.872217 | 2.301233 |
| シンガポール | Apple Marina Bay Sands | 1.283286 | 103.857547 |
| オーストラリア | Apple Sydney | -33.868890 | 151.206780 |

## プライバシーとネットワークの透明性

- **テレメトリゼロ、ローカルファースト**：デバイス名・シリアル番号・UDID・位置履歴・クラッシュログを記録しません。バックグラウンド常駐プロセス、アカウントシステム、データ送信の仕組みはいっさいありません。
- **プロセス間の分離**：デバイス識別子はバックグラウンドのエンジンプロセス内でのみ使用され、フロントエンドの UI はランダムな一時トークンだけでやり取りします。ディスクへの書き込みやログへの記録はなく、サードパーティライブラリの生の出力や例外テキストは破棄されます。
- **ネットワーク挙動の透明性**：
  - 位置の変更はすべて、お使いの PC と手元のデバイスの間の USB チャネル内で完結します。
  - パーソナライズされた開発者向けディスクイメージ（DDI）を初めてマウントする際は、一致する署名済みイメージをダウンロードするため、Apple の公式サーバーに接続する場合があります。
  - **「You Are Here」** をクリックすると、公開 IP 位置情報サービス（ipapi.co / ipwho.is）に対して読み取り専用の HTTPS クエリを発行し、おおよその参照座標を入力します。このクエリはデバイスのハードウェア識別子を一切送信せず、位置情報のログも記録しません。

## アーキテクチャ

- **フロントエンド**：`src/main.cpp` — C++20 / Win32 / GDI+ のシングルウィンドウアプリケーション。地図とコントロールを自前で描画し、DPI スケーリングに対応します。
- **エンジン**：`backend/bridge.py` — PyInstaller で `engine/meridian-engine.exe` に凍結されます。フロントエンドとは匿名パイプ経由で JSON Lines（stdin にコマンド / stdout にイベント）をやり取りし、シェルを介さず、ネットワークのリスナーも開きません。
- **デバイスチャネル**：USB 検出 → ペアリングとデベロッパモードの確認 → パーソナライズ DDI のマウント → UserspaceRsdTunnel → DVT LocationSimulation。セッション中は 2 秒ごとに USB の接続状態を確認し、DDI のダウンロードなど一部のステップを除いて、各ステップにタイムアウトの上限が設定されています。
- 詳細な設計は [docs/architecture.md](../architecture.md) を参照してください。

## ソースからのビルド

### 1. WSL での C++ フロントエンドのクロスコンパイル

Ubuntu 24.04（WSL 2）での MinGW-w64 によるクロスコンパイルを推奨します。

```bash
sudo apt-get update
sudo apt-get install -y g++-mingw-w64-x86-64-posix cmake ninja-build
cd /mnt/c/path/to/meridian
bash scripts/build-wsl.sh
```

成果物は `.build/windows/Meridian.exe` に出力され、GCC ランタイムが静的リンクされます。

### 2. Windows での Python エンジンの凍結とパッケージング

Windows PowerShell（Python 3.12 x64）で、次の順に実行します。

```powershell
py -3.12 -m venv .build/venv
.build/venv/Scripts/python.exe -m pip install -r requirements-lock.txt pyinstaller==6.19.0
.build/venv/Scripts/python.exe -m unittest discover -s tests -v
./scripts/package.ps1 -Python .build/venv/Scripts/python.exe
```

`scripts/package.ps1` は次の処理を順に実行します。全ユニットテスト → エンジンを `release/Meridian/engine` に凍結 → エンジンとフロントエンドのセルフテスト（`--self-test`）→ プライバシーおよび機密情報の監査 → `Meridian-0.1.0-windows-x64.zip`・ソースアーカイブ・SHA256 チェックサム一覧の生成、続いてポータブルパッケージのスモークテスト。CI ワークフローは [.github/workflows/build.yml](../../.github/workflows/build.yml) にあります。

### 3. コマンドラインとセルフテストツール

- `ios_location_tool.py`：オプションのコマンドラインフロントエンド。例：`python ios_location_tool.py --preset 1`、`python ios_location_tool.py --lat 37.334643 --lon -122.008972`、`--clear`（事前に `requirements.txt` の依存関係のインストールが必要）。
- `diagnose_system.py`：JSON 形式で依存関係のセルフチェックを出力します（OS、Python および pymobiledevice3 のバージョン、座標検証の結果）。
- `Meridian.exe --self-test report.json`：ネイティブ UI のセルフテストを実行します。`Meridian.exe --render-preview out.png [ページ 0-2] [言語 0-2]`：UI プレビューをオフスクリーンでレンダリングします。
- `engine/meridian-engine.exe --self-test`：凍結エンジンのインポートのみのセルフテスト（デバイスには接続しません）。

## コントリビューション

互換性・アクセシビリティ・地図操作・文言の改善を歓迎します。規約は [CONTRIBUTING.md](../../CONTRIBUTING.md) を参照してください。主なポイント：

- バックエンドの stdout には匿名の JSON イベントのみを流してください。生の例外・UDID・デバイス名・完全なコマンドログを追加しないでください。
- 「コマンドを送信した」を「物理的な位置が検証された」と書かないでください。復元に失敗した場合は UI 上で必ず表示される必要があります。
- デバイスロジックを変更した後は `python -m unittest discover -s tests -v` を実行してください。
- Issue の報告には、iOS のバージョン・機種カテゴリ・アプリのバージョン・匿名のエラーコード・再現手順のみを含めてください。ペアリング記録・Apple ID・シリアル番号・個人の位置情報は提出しないでください（[SECURITY.md](../../SECURITY.md) を参照）。

## 免責事項と利用規約

> [!IMPORTANT]
> 本プロジェクトは、モバイル開発テストおよび技術研究のためのオープンソースツールです。

1. **用途の制限**：モバイルアプリ開発者による LBS シナリオのデバッグ、地域をまたぐ地図業務のテスト、下位層通信プロトコルの学術研究にのみ供するものとします。
2. **濫用の禁止**：法令に違反する行為、第三者の正当な権利を侵害する行為、公平な競争を損なう行為に本ソフトウェアを使用してはなりません。以下に限りません。
   - 配車・貨物・即時配送などのプラットフォームにおける虚偽の受注・注文の横取り・配車詐欺；
   - 企業の勤怠管理ソフトウェアにおける虚偽の位置情報・打刻詐欺；
   - オンラインゲームの公平性を損なうチート・ボット・利益の不正取得；
   - 規制政策の回避や、第三者の利用規約（ToS）への違反。
3. **責任の免除**：本ソフトウェアの直接的または間接的な使用・配布に起因して個人または組織が被った法的紛争・行政処分・アカウント停止・データ損失・ハードウェア障害について、プロジェクトの作者およびコントリビューターは一切の責任を負いません。本ソフトウェアをダウンロード・クローン・ビルド・実行した時点で、本規約を読み、理解し、遵守することに同意したものとみなします。

## ライセンスと謝辞

- 本プロジェクトは **[GPL-3.0-or-later](../../LICENSE)** ライセンスでオープンソース化されています。
- デバイス通信プロトコルは [pymobiledevice3](https://github.com/doronz88/pymobiledevice3) 11.12.5（GPL-3.0-or-later）に基づいています。
- JSON パースには [nlohmann/json](https://github.com/nlohmann/json) 3.12.0（MIT。`third_party/` に同梱）を使用しています。
- 地図データには [Natural Earth](https://www.naturalearthdata.com/) の 1:110m 陸地データ（パブリックドメイン）を使用しています。
- その他のサードパーティ依存関係とライセンス全文は、[THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md) およびリリースパッケージ内の `licenses/` ディレクトリを参照してください。
- 本プロジェクトは独立したオープンソースツールであり、Apple Inc. との公式な関連や商業的な関係はありません。

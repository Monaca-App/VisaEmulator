<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# VisaEmulator - ハイブリッド IVI VISA / GPIB 仮想計測器エミュレータ

👉 [← GpibAddIn 統合本体に戻る](https://github.com/Monaca-App/GpibAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Protocol](https://img.shields.io/badge/Protocol-IVI%20VISA%20%2F%20IEEE%20488.1%2F488.2-green.svg)]()
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8%20%2B%20Native%20Shim-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-Hybrid%20DLL%20%2B%20NamedPipe-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Planned%20%2F%20Active-brightgreen.svg)]()

## 📖 概要

**VisaEmulator** は、実機の GPIB 計測器や NI-VISA / Keysight IO Libraries が手元にない開発環境・CI 環境でも、 **本物の IVI VISA C API（`visa64.dll` / `visa32.dll` 互換ネイティブシム DLL）経由で `Monaca GPIB` と通信検証できるハイブリッド型 VISA エミュレータ** です。

Excel 計測自動化アドイン **[GpibAddIn](https://github.com/Monaca-App/GpibAddIn)** や `GPIB.exe` の「**VISA (推奨・既定)**」バックエンドとそのまま接続でき、バス制御（`REN` / `LLO` / `DCL` / `IFC`）・機器制御（`GTR` / `SDC` / `GET` / `SND` / `REC` / `SPL`）・`SRQ` 割り込み・タイムアウト／I/O 異常注入を PC 1 台で再現できます。

> [!NOTE]
> **詳細マニュアルのご案内**  
> 画面操作・接続手順・異常注入・カスタム SCPI 応答登録の詳細は **[VisaEmulator 操作説明書](./Manual/VisaEmulator操作説明書.Md)** をご参照ください。

> [!IMPORTANT]
> ### 💡 本製品最大の設計思想・特長
> **「本物の IVI VISA 経路をそのまま通せる、NI-VISA 衝突ゼロのハイブリッド仮想 GPIB 環境」**
>
> * **実機・NI-VISA ランタイム一切不要**: CRT 依存ゼロ（`kernel32.lib` のみ・数 KB）の純 Win32 ネイティブ互換 DLL（`MonacaVisaEmu64.dll` / `MonacaVisaEmu32.dll`）が `VisaGpibDriver` からの `LoadLibrary` / `GetProcAddress` 呼び出しを受け、NamedPipe（`\\.\pipe\MonacaVisaEmulator`）で GUI エミュレータへ転送します。
> * **既存の NI-VISA / Keysight VISA 環境と完全共存**: `VisaEmulator.exe` が起動中（NamedPipe 稼働中）の場合のみ自動でエミュレータ DLL を優先ロードし、終了時は即座にシステム標準の `visa64.dll` / `visa32.dll` へ戻ります。システム DLL の上書きは不要です。
> * **IEEE 488.1 / 488.2 バス制御と異常注入をリアルタイム操作**: 既定で 3 台の仮想計測器（`GPIB0::22` `AG_3458A_01`、`GPIB0::23` `AG_3458A_02`、`GPIB0::5` `E3631A_PSU`）を内蔵し、`REN` / `LLO` / `IFC` / `DCL` 状態ランプ、手動 `SRQ` 発火、タイムアウト（`VI_ERROR_TMO`）や I/O エラー（`VI_ERROR_IO`）の動的注入、カスタム SCPI 応答登録をリアルタイムに行えます。

```mermaid
flowchart LR
    GPIB["Monaca GPIB / GpibAddIn\n(VisaGpibDriver)"] -->|"LoadLibrary / IVI VISA C API\n(16 関数)"| Shim["ネイティブ互換シム DLL\nMonacaVisaEmu64.dll / 32.dll\n(CRT 依存ゼロ)"]
    Shim -->|"NamedPipe RPC\n\\\\.\\pipe\\MonacaVisaEmulator"| Emu["VisaEmulator.exe\n(仮想 GPIB0 バス ＋ 仮想計測器群)"]
    Emu -->|"リアルタイム表示・操作"| UI["GUI ダッシュボード\nREN/LLO ランプ・SRQ 発火・異常注入・通信トレース"]
```

---

## ✨ 主な機能・特徴

1. **ハイブリッド IVI VISA 互換アーキテクチャ（全 16 API 完全対応）**
   * `viOpenDefaultRM` / `viOpen` / `viClose` / `viWrite` / `viRead` / `viGpibControlREN` / `viGpibSendIFC` / `viGpibCommand` / `viClear` / `viAssertTrigger` / `viReadSTB` 等の主要 16 関数をネイティブシム DLL で実装し、64bit / 32bit 双方のクライアントから利用できます。
2. **仮想 GPIB バス＆計測器管理（アドレス 0〜30 対応）**
   * 起動直後から DMM 2 台（`GPIB0::22`, `GPIB0::23`）および直流電源 1 台（`GPIB0::5`）の計 3 台がオンライン待機。必要に応じて任意のプライマリアドレス（`1〜30`）の仮想計測器を追加・削除・オンライン切替できます。
3. **IEEE 488.1 / 488.2 バス制御・SRQ 発火・異常注入**
   * `REN` / `LLO` / `DCL` / `IFC` / `GTR` / `SDC` / `GET` / `SPL` の状態遷移を画面ランプで即時可視化。さらに、手動 `SRQ` 発火、応答遅延（ms）、タイムアウト（`VI_ERROR_TMO`）、I/O エラー（`VI_ERROR_IO`）の動的注入に対応します。
4. **カスタム SCPI 応答登録 ＆ リアルタイム通信トレース**
   * 任意の SCPI クエリと応答文字列を GUI から即時登録でき、全 API 呼び出しの時刻・対象リソース・送信／受信データ・ステータスコードをリアルタイム一覧表示します。

---

## 🔌 対応 IVI VISA API 一覧（全 16 関数）

| カテゴリ | 対応関数 | エミュレータ挙動 |
| :--- | :--- | :--- |
| **セッション管理** | `viOpenDefaultRM`, `viOpen`, `viClose` | `GPIB0::INTFC`（ボード）および `GPIB0::{prm}[::{scd}]::INSTR`（機器）のセッション管理 |
| **データ送受信** | `viWrite`, `viRead` | SCPI 解析（`*IDN?`, `*RST`, `*CLS`, `*OPC?`, `*STB?`, `SYST:ERR?`, `MEAS:VOLT/CURR/RES?`, カスタム応答） |
| **バス・機器制御** | `viGpibControlREN`, `viGpibSendIFC`, `viGpibCommand`, `viClear`, `viAssertTrigger`, `viReadSTB` | `REN`, `LLO`（`0x11`）, `DCL`（`0x14`）, `IFC`, `GTR`/`GTL`, `SDC`, `GET`, `SPL`（8bit STB ＋ SRQ クリア） |
| **属性・探索・診断** | `viSetAttribute`, `viGetAttribute`, `viFindRsrc`, `viFindNext`, `viStatusDesc` | タイムアウト／終端文字／EOI 属性保持、オンライン仮想計測器のリスナ自動探索、ステータス説明返却 |

---

## 🖥️ メイン画面イメージ

![VisaEmulator メイン画面イメージ](./Manual/images/visa_emulator_main.svg)

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **必須ランタイム** | .NET Framework 4.8（ネイティブシム DLL は CRT 依存ゼロ・追加ランタイム不要） |
| **必要権限** | 一般ユーザー権限で動作可能（管理者権限・ドライバインストール・OS 再起動不要） |
| **連携対象** | `GpibAddIn` / `GPIB.exe`（「VISA (推奨・既定)」バックエンド）および標準 IVI VISA クライアント |

---

## 🚀 セットアップ・起動手順

<a href="https://github.com/Monaca-App/VisaEmulator/raw/main/Setup/VisaEmulator_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`VisaEmulator_Setup.zip`](https://github.com/Monaca-App/VisaEmulator/raw/main/Setup/VisaEmulator_Setup.zip)）が直接ダウンロードされます。展開後、`VisaEmulator\setup.exe`（または `VisaEmulator.Setup.msi`）を実行してください。

### インストール・起動ステップ
1. 配布アーカイブ **[`VisaEmulator_Setup.zip`](https://github.com/Monaca-App/VisaEmulator/raw/main/Setup/VisaEmulator_Setup.zip)** を展開し、 **`VisaEmulator/`** フォルダ内の **`setup.exe`** （または **`VisaEmulator.Setup.msi`** ）を実行します。
   * ※ インストール時は管理者権限（UAC 承認）が必要です（NI-VISA やカーネルドライバの導入・OS 再起動は不要）。
   * ※ 既定のインストール先は `C:\Program Files (x86)\Monaca_App_Store\Monaca VisaEmulator\` です。
2. 10 分間の試用制限を解除して継続利用する場合は、`VisaEmulator.License` をライセンスフォルダ（推奨：`%USERPROFILE%\Desktop\Monaca\License\`）へ配置します。
3. スタートメニューまたはインストールフォルダ内の **`VisaEmulator.exe`** を起動します（通常運用は標準ユーザー権限で動作します）。

### ⚠️ インストール・初回起動時にセキュリティ確認が表示される場合
* **Microsoft Defender SmartScreen（「Windows によって PC が保護されました」）**: 画面内の **「詳細情報」** → **「実行」** をクリックしてください。
* **ダウンロードファイルのブロック**: ファイルのプロパティ（「全般」タブ下部）で **「許可する」** （または「ブロックの解除」）にチェックを入れて適用してください。

### アンインストール手順
* 稼働中の `VisaEmulator.exe` を終了した上で、Windows の「設定」>「アプリ」>「インストールされているアプリ」から **`Monaca VisaEmulator`** を選択してアンインストールしてください。

---

## 🔰 クイックスタート（実機なしで GPIB 通信を試す 3 ステップ）

1. **`VisaEmulator.exe` を起動**: 起動と同時に NamedPipe サーバ（`\\.\pipe\MonacaVisaEmulator`）が自動開始し、既定の 3 台（アドレス `22`, `23`, `5`）が待機状態になります。
2. **`Monaca GPIB` で「VISA (推奨・既定)」を選択して接続**: プロパティ画面「プロファイル・バックエンド」タブで **VISA (推奨・既定)** を選び、接続ボタンをクリックします（エミュレータ稼働中は自動で `MonacaVisaEmu64.dll` / `MonacaVisaEmu32.dll` へ接続されます）。
3. **バス制御・SCPI 送受信・SRQ を検証**: `REN` / `LLO` / `DCL` / `IFC` / `GTR` / `SDC` / `GET` / `SND` / `REC` / `SPL` を押下すると、`VisaEmulator` 画面上のランプ・計測器状態・リアルタイムトレースへ即座に反映されます。

---

## ⚙️ 設定ファイル・プロファイル管理

* **アプリ設定（`Setting.xml`）**: ウィンドウ位置・サイズ、表示言語（日本語 / 英語 / OS 自動）、フォントサイズ、最後に使用した構成を自動保存します。
* **仮想計測器プロファイル（XML）**: 仮想計測器リスト・カスタム SCPI 応答ルール・異常注入設定を XML ファイルとして保存・読込でき、チーム内での検証環境共有に活用できます。

---

## 💳 ライセンス・購入プラン（VisaEmulator）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時でも、起動から **10 分間の期間限定版** として全機能を動作確認できます。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥88,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=visa_emulator) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥8,000** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=visa_emulator) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥2,700** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=visa_emulator) |

### 📋 ご購入・ライセンス発行の流れ
1. **メールアドレス確認**: お申込みリンクから、ライセンスファイルを受信するメールアドレスを入力して送信します。
2. **決済案内メールの受信**: 送信用メールアドレス **「sales@monaca-app-store.com」** より決済リンクのご案内メールが即時届きます。
3. **Stripe 決済**: ご希望プランのボタンをクリックし、カード情報とともにご利用 PC の **「PC名」** および **「ユーザー名」** を入力して決済を完了します。
4. **ライセンス自動配信・配置**: 届いた暗号署名入りライセンスファイル（`VisaEmulator.License`）を `%USERPROFILE%\Desktop\Monaca\License\`（または `%USERPROFILE%\Desktop\Monaca\`）へ配置して起動すると制限が解除されます。

* ※ サブスクリプションプランは自動更新しません。更新時は再度申し込んでください。

> [!IMPORTANT]
> **1 ユーザー（OS ユーザー名判定・PC 間移動可）ライセンスです**  
> 決済画面では他製品と共通形式で `PC_Name` と `User_Name` を入力しますが、`VisaEmulator` 実行時は **「ログインユーザー名（`User_Name`）」のみ** で判定するため、同一ユーザーであれば PC 間移動が可能です。

### 🔍 `PC_Name` および `User_Name` の確認方法
コマンドプロンプトまたは PowerShell で `whoami` を実行し、`PC名\ユーザー名` の左辺を `PC_Name`、右辺を `User_Name` としてご入力ください。

---

## ❓ よくある質問（FAQ）

### Q1. NI-VISA や Keysight IO Libraries がインストールされている PC でも使えますか？
**A.** はい、完全に共存できます。`VisaEmulator.exe` を起動している間だけ `MonacaVisaEmu64.dll` / `MonacaVisaEmu32.dll` へ自動接続し、`VisaEmulator.exe` を終了すれば通常通りシステム導入済みの `visa64.dll` / `visa32.dll`（実機 GPIB）へ接続されます。

### Q2. 外部の汎用 VISA クライアントからも使えますか？
**A.** はい。`VisaEmulator.exe` 出力フォルダ配下の `Shim\visa64.dll`（64bit）または `Shim\visa32.dll`（32bit）をクライアントアプリと同一フォルダへ配置すれば、標準 IVI VISA 互換 DLL として接続できます。

### Q3. 独自の SCPI コマンド応答をテストしたい場合は？
**A.** 左下「選択計測器の設定・異常注入・カスタム SCPI」パネルで `SCPI/応答`（例：`SYST:VER?` と `1999.0`）を入力して **`カスタム応答登録`** をクリックすると、即時反映されます。

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: GitHub の Issue またはポータルページのお問い合わせ窓口までご連絡ください。

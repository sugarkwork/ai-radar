---
name: "Mijia Desktop"
genre: "other"
url: "https://github.com/ALittlePandaMan/mijia-desktop"
repo: "ALittlePandaMan/mijia-desktop"
license: "MIT"
stars: 668
language: "Rust"
created: "2026-11-08"
updated: "2026-12-25"
forks: 58
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 34123
archived: false
flags: ["unverified"]
risk_notes: "利用できる機能はデバイスの型番、ファームウェア、アカウント権限に依存する。Linux/macOSは実験版で、手動更新などの制限がある。Windows正式版の主な対応対象はWindows 10/11 x64で、WebView2 Runtimeが必要。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RoundtableSpace/status/2133249547136794832"]
fetched_at: "2026-12-25T23:28:17.373774+00:00"
---

# Mijia Desktop

## 出来ること

- 米家（Xiaomi Home / Mi Home）アカウントの家庭・部屋・デバイスをPCから管理し、デバイスカードから制御できます。Windowsではデスクトップにデバイスカードを固定できます。対応機種ではカメラのライブ表示、再生、双方向通話、スクリーンショット、録画が可能とREADMEに記載されています。内蔵MCPサービスを互換AIアシスタントに接続して、デバイス制御、読取値の確認、シーン起動を行えます。

## 目的・背景

- READMEによると、米家アプリ利用者向けの第三者製オープンソースクライアントです。スマートフォンの米家アプリでQRコードを読み取り、同じアカウントの家庭やデバイスをPCから管理します。小米・米家との提携関係はないとREADMEに明記されています。

## 依存関係

- README記載のWindows利用条件はMicrosoft Edge WebView2 Runtimeです。ソースから起動する場合はGit、Node.js、Rust、Tauriのシステム依存関係が必要で、手順ではnpm ciを実行します。

## 実行条件

- 正式版の主な対象はWindows 10/11 x64。Windows ARM64は実験版で、Linux実験版はx64/ARM64のDEB・RPM形式でWebKitGTK 4.1とSecret Serviceが必要です。macOS 12以降の実験版はIntelとApple Silicon向けで、未公証の一時署名と記載されています。Linux/macOSでは手動更新が必要で、デスクトップカード、Windowsネイティブ通知、内蔵FFmpegソフトウェアデコードへのフォールバックがなく、一部映像ストリームを再生できない場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップ版をGitHub Releasesから取得して起動し、スマートフォンの米家アプリでQRコードを読み取ってログイン、家庭を選択します。プラグインは「設定 → プラグイン → 商店」から検索・インストールできます。ソースから起動する場合は、README記載の順に `git clone https://github.com/ALittlePandaMan/mijia-desktop.git`、`cd mijia-desktop`、`npm ci`、`npm run tauri -- dev` を実行します。

## 変更履歴

- 2026-12-25: 初回登録

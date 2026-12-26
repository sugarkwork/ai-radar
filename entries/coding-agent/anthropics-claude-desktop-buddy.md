---
name: "claude-desktop-buddy"
genre: "coding-agent"
url: "https://github.com/anthropics/claude-desktop-buddy"
repo: "anthropics/claude-desktop-buddy"
license: "unknown"
stars: 2770
language: "C++"
created: "2026-04-09"
updated: "2026-04-16"
forks: 481
open_issues: 32
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1759
archived: false
flags: ["unverified"]
risk_notes: "元投稿はClaude Codeの一般的な機能や文書20件を紹介しているが、確認済みREADMEはClaude DesktopのHardware Buddy向けESP32ファームウェア。両者の関係はREADMEから確認できないため、元投稿の紹介内容とこのリポジトリを同一視しない。READMEではClaude for macOS and Windowsと記載されているが、対応するアプリの版・OS別条件、ライセンスの詳細は確認できない。README記載の機能・仕様は独立実測していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2132701160502899067"]
fetched_at: "2026-12-26T13:15:11.824742+00:00"
---

# claude-desktop-buddy

## 出来ること

- READMEによると、Claude for macOS and WindowsのClaude CoworkおよびClaude CodeをBLE経由でMakerデバイスに接続し、権限確認や最近のメッセージなどを表示できる。サンプルはESP32向けのデスクトップペットで、デバイス上から権限要求を承認・拒否できる。GIFキャラクターパックをHardware BuddyウィンドウへドロップしてBLE転送する手順も記載されている。

## 目的・背景

- READMEでは、MakerがClaudeと連携するハードウェアを作れるよう、オプトインの軽量APIを提供する例として説明されている。BLE APIはデスクトップアプリのDeveloper Modeでのみ利用可能で、Makerおよび開発者向け、公式サポート対象の製品機能ではないと記載されている。

## 依存関係

- README記載では、ファームウェアはESP32とArduino frameworkを対象とし、ディスプレイ・IMU・ボタン用にM5StickCPlusライブラリへ依存する。PlatformIO Coreをインストールして書き込む。別のピン配置の基板で使う場合は、ドライバを差し替えるforkが必要とされている。

## 実行条件

- README記載の対象はESP32とM5StickC Plus向け。ClaudeとのペアリングにはデスクトップアプリでDeveloper Modeを有効にし、Developer → Open Hardware Buddy…から接続する。初回接続時はmacOSのBluetooth許可が必要と記載されている。ファームウェアの書き込み例は `pio run -t upload`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. PlatformIO Coreをインストールする。2. ファームウェアを `pio run -t upload` で書き込む。3. ClaudeのデスクトップアプリでHelp → Troubleshooting → Enable Developer Modeを選び、Developer → Open Hardware Buddy…からConnectしてデバイスを選ぶ。4. GIFキャラクターを使う場合は、`manifest.json` と96px幅のGIFを含むフォルダーをHardware Buddyウィンドウへドロップする。フォルダー全体は1.8MB未満とREADMEに記載されている。

## 変更履歴

- 2026-12-26: 初回登録

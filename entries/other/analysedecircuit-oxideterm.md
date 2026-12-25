---
name: "OxideTerm"
genre: "other"
url: "https://github.com/AnalyseDeCircuit/oxideterm"
flags: ["unverified"]
risk_notes: "メモリ使用量はREADME掲載の作者による比較値で、独立実測は未確認。投稿のGPUIによるネイティブ描画について、READMEではGPU描画と説明している。"
repo: "AnalyseDeCircuit/oxideterm"
stars: 2487
forks: 227
open_issues: 50
size_kb: 308053
language: "Rust"
created: "2026-01-21"
updated: "2026-12-24"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2133546743643922832"]
fetched_at: "2026-12-25T03:10:38.293894+00:00"
---

# OxideTerm

## 出来ること

- SSH、SFTP、Mosh、RDP/VNCなどの接続を管理し、端末・ファイル転送・リモートIDE・ポート転送を同じタブ内に配置できる。READMEによるとClaude CodeとCodexはACPで接続でき、MCP経由の端末アクセスには取り消し可能な権限がある。

## 目的・背景

- サーバー管理で端末、ファイル管理、編集、監視の各アプリを切り替える負担を減らすためのSSHクライアント。AIは任意で、オフラインモードでは更新確認やプラグイン市場へのリクエストを停止できると作者は説明している。

## 依存関係

- GPU描画にGPUIを使用。READMEではElectronやWebViewを使用しないと説明している。

## 実行条件

- デスクトップ版はmacOS、Windows、Linuxに対応するとREADMEに記載。AI機能は有効化が必要。iOS・Android版は別リポジトリ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDownloadから最新リリースを開く。起動画面でローカル端末を開くか、既存のSSH接続をインポートして内容をプレビューし、保存する。接続後はサイドバーから端末、SFTP、IDE、ポート転送を開ける。

## 変更履歴

- 2026-12-25: 初回登録

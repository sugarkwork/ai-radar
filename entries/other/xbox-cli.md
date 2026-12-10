---
name: "XBOX CLI"
genre: "other"
url: "https://github.com/xbox/cli"
repo: "xbox/cli"
license: "MIT"
stars: 790
language: "C#"
created: "2026-10-21"
updated: "2026-12-09"
forks: 40
open_issues: 4
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 15
size_kb: 6027
archived: false
flags: ["unverified"]
risk_notes: "技術プレビューのため、コマンドと出力はリリース間で変わる可能性がある。README記載の手順・機能は独立実測していない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/Shoumya23/status/2130861262167032044"]
fetched_at: "2026-12-10T16:23:42.927290+00:00"
---

# XBOX CLI

## 出来ること

- Xboxゲームのビルド、リリース、運用をターミナル、スクリプト、AIエージェントから行うCLI。READMEではゲームやSandbox、テストアカウント、Playtest、Xboxサービス設定、PlayFabのタイトルデータやマルチプレイヤーサーバーなどを扱うコマンドが案内されている。

## 目的・背景

- Xbox開発者アカウントでの作業をターミナル、スクリプト、AIエージェントから行うためのCLI。公式READMEによると技術プレビューで、コマンドと出力はリリース間で変わる可能性がある。

## 依存関係

- READMEでは.NETのインストールは不要とされている。

## 実行条件

- README記載の導入方法は、WindowsではWinGet、macOSまたはLinuxではHomebrew、またはmacOS/Linuxでインストールスクリプトを実行する方法。利用開始時はブラウザーを開いてサインインする。PlayFabタイトルを利用する場合、対象タイトルでAdmin権限が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsでは `winget install XBOX.cli`、macOS/Linuxでは `brew install xbox/tap/cli` を実行するか、公式README記載のインストールスクリプトを使用する。続けて `xbox auth login` でサインインし、`xbox seller list` でSeller IDを確認する。`xbox context set seller-id <SELLER_ID>` で組織のSeller IDを設定し、`xbox game list` でゲーム一覧を表示する。

## 変更履歴

- 2026-12-10: 初回登録

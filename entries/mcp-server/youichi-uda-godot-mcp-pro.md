---
name: "Godot MCP Pro Free Edition"
genre: "mcp-server"
url: "https://github.com/youichi-uda/godot-mcp-pro"
flags: ["unverified"]
risk_notes: "READMEが説明するこのリポジトリの配布物はFree Edition。別途、有料のfull versionがある。READMEでは価格を一括15ドルと記載しているが、価格や販売状況の最新性はこの確認では未確認。 GitHub APIでライセンスを確認できていません。"
repo: "youichi-uda/godot-mcp-pro"
stars: 666
forks: 83
open_issues: 1
size_kb: 5966
language: "GDScript"
created: "2026-02-24"
updated: "2026-12-28"
archived: false
license: "unknown"
commits_30d: 38
commits_90d: 41
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2129901237831078028"]
fetched_at: "2027-01-02T11:20:03.831815+00:00"
---

# Godot MCP Pro Free Edition

## 出来ること

- Godot 4.4以降のエディターに接続し、シーン、ノード、スクリプト、プロパティ、シグナル等を扱うMCPサーバーとプラグイン。実行中ゲームのノードやスクリプト変数を確認し、入力をシミュレートして、ゲーム画面やエディターのスクリーンショット、エラー、ログを取得できる。README記載のFree Editionは63ツール。ブレークポイントには対応せず、コードを行単位で追う機能もない。

## 目的・背景

- AIアシスタントからGodotエディターと実行中ゲームを操作し、変更後にゲームを動かして確認するワークフローを提供する。READMEによると、実行中の値を変更して試せるが、その値の変更はゲーム終了時に失われ、恒久的な修正はスクリプトに反映する。

## 依存関係

- Godot 4.4以降とMCPクライアントが必要。Windows向けダウンロードにはNode.jsが含まれ、macOS/LinuxではセットアップがNode.jsの取得を案内する。ソースから構築する場合はNode.js/npmを使い、README記載の手順は`npm ci`、`npm run build`、セットアップコマンド。C#を使う場合はGodot .NETエディターと.NET SDKが必要。Godot 4.4〜4.7ではSDK 8以降、4.8ではSDK 10以降とREADMEに記載。

## 実行条件

- Windowsでは`setup.cmd`、macOS/Linuxでは`sh setup.sh`を実行し、Godotプロジェクトと利用するAIクライアントを選ぶ。その後、Godotでプロジェクトを開き、プロジェクトフォルダーからAIクライアントを起動する。手動導入では`addons/godot_mcp`をプロジェクトにコピーしてプラグインを有効化し、クライアント設定にサーバーを登録する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: GitHub Releasesから`godot-mcp-pro-free-…zip`を取得して展開。Windowsは`setup.cmd`、macOS/Linuxは`sh setup.sh`を実行してプロジェクトとAIクライアントを選択。Godotでプロジェクトを開いてから、プロジェクトフォルダーでAIクライアントを起動する。READMEはGitHubの「Code > Download ZIP」とSource codeアーカイブについて、すぐ使える配布物ではないと案内している。

## 変更履歴

- 2027-01-02: 初回登録

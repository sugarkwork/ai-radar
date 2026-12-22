---
name: "PeaProxy"
genre: "model-serving"
url: "https://github.com/ks1686/peaproxy"
repo: "ks1686/peaproxy"
license: "MIT"
stars: 8
language: "Go"
created: "2026-09-26"
updated: "2026-12-19"
forks: 2
open_issues: 3
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 100
size_kb: 3003
archived: false
flags: ["unverified"]
risk_notes: "READMEはサブスクリプションOAuthについてプロバイダー規約違反やアカウント停止の可能性を警告しています。また、Kilo、MiniMax、Poe、Z.AI Coding Planのログインは未テストと記載されています。無料枠や「ほぼ無制限」といった投稿の主張はREADMEから確認できません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/beautysheep1/status/2135044624842682838"]
fetched_at: "2026-12-22T02:33:23.447519+00:00"
---

# PeaProxy

## 出来ること

- Go製のローカルAIゲートウェイ。READMEによると、OpenAI形式・Claude形式・Responses形式のlocalhostエンドポイント、ライブモデルカタログ、CLI、ブラウザーUIを提供します。APIキー、ローカル実行環境、サブスクリプションOAuthを接続できます。OAuthは規約違反やアカウント停止のリスクがあると作者が警告しています。

## 目的・背景

- コーディングツールなどを単一のローカルエンドポイントへ接続し、APIキーやローカルランタイムを優先しつつ、必要に応じてサブスクリプションOAuthを利用できるようにする構成です。OAuthは作者が「自己責任」とし、公式な利用経路としてAPIキーを推奨しています。

## 依存関係

- Goで実装されています。`go install`にはGo 1.26以降が必要とREADMEに記載されています。パッケージマネージャー経由の導入方法も掲載されています。

## 実行条件

- README記載の導入先はmacOS/Linux（Homebrew）、Arch（AUR、x86_64・aarch64）、Windows（Scoop、x64・arm64）です。Goからの導入も案内されています。接続先によってAPIキー、ローカルランタイム、またはサブスクリプションOAuthが必要です。OAuth対応プロバイダーの一部は未テストとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsではREADMEの手順に従い、`scoop bucket add ks1686 https://github.com/ks1686/scoop-bucket`、`scoop install peaproxy`、`peaproxy --version`、`peaproxy serve`を実行します。ほかにHomebrew、AUR、Goからの導入手順もREADMEにあります。

## 変更履歴

- 2026-12-22: 初回登録

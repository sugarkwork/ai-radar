---
name: "Maestro"
genre: "eval"
url: "https://github.com/mobile-dev-inc/Maestro"
repo: "mobile-dev-inc/Maestro"
license: "Apache-2.0"
stars: 16873
language: "Kotlin"
created: "2022-03-31"
updated: "2026-12-23"
forks: 1088
open_issues: 499
commits_30d: 35
commit_cadence: "daily"
commits_90d: 99
size_kb: 1098372
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2137322645481734180"]
fetched_at: "2026-12-27T23:27:34.316496+00:00"
---

# Maestro

## 出来ること

- Android、iOS、Webアプリ向けのUI・E2Eテストを、YAMLのフローとして記述して実行できる。READMEでは、Maestro MCPを使うとMCP対応のコーディングエージェントがエミュレーター、シミュレーター、またはAndroid実機を確認・操作し、画面要素の検査、タップ、スクロール、アサーションを行えると説明している。物理iOS端末は未対応。

## 目的・背景

- アプリを作った後にUI上で動作を確かめ、繰り返し実行できるE2Eテストを用意するためのフレームワーク。READMEは、アクセシビリティ層を通じた操作、単一バイナリでの導入、YAMLコマンド列によるフローを設計上の特徴として挙げている。

## 依存関係

- READMEによると、CLIの実行にはJava 17以上が必要。READMEはドライバー、SDK、追加依存なしで導入できると説明している。

## 実行条件

- READMEに記載されたCLIの導入対象はmacOS、Linux、Windows（WSL）。通常のWindows向け手順はインストール文書を参照するよう案内されている。フローはAndroid・iOS・Webを対象とし、エミュレーター、シミュレーター、ブラウザー、Android実機で実行できる。物理iOS端末は未対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Java 17以上を用意し、`java -version`で確認する。2. macOS、Linux、またはWindows（WSL）でREADME記載のインストールコマンド `curl -fsSL "https://get.maestro.mobile.dev" | bash` を実行する。3. YAMLに`appId`と`launchApp`、`tapOn`などのコマンドを記したフローを作成し、Maestro CLIで実行する。MCP連携の設定はREADMEが案内するMaestro MCP docsを参照。

## 変更履歴

- 2026-12-27: 初回登録

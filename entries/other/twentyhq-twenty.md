---
name: "Twenty"
genre: "other"
url: "https://github.com/twentyhq/twenty"
repo: "twentyhq/twenty"
license: "unknown"
stars: 62161
language: "TypeScript"
created: "2022-12-01"
updated: "2026-12-12"
forks: 10398
open_issues: 133
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3837665
archived: false
flags: ["unverified"]
risk_notes: "元投稿にあるn8nなどとの連携や、新規リードへの自動フォローアップの構成・効果は、添付READMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/RoundtableSpace/status/2121290746393493744"]
fetched_at: "2026-12-12T00:26:24.901188+00:00"
---

# Twenty

## 出来ること

- READMEはTwentyを、技術チームが複雑な業務ニーズに合わせてカスタマイズできるCRMと説明し、オブジェクト、ビュー、ワークフロー、エージェントを機能として挙げている。

## 目的・背景

- 業務の変化に合わせて拡張できるCRMを構築し、アプリをコードとして定義・公開するための基盤として紹介されている。

## 依存関係

- 添付READMEでは、CRM本体の依存関係は確認できない。アプリ開発手順にはTwenty CLIとYarnを使う例がある。

## 実行条件

- READMEにはCloud利用、自前インフラでのDocker Composeによるセルフホスト、ローカル開発の案内がある。個別のOS要件や詳細な実行条件は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載されたアプリ作成例は、`npm install -g twenty`、`twenty app init my-app`、`cd my-app`、`yarn install`の順に実行する。オブジェクトなどをコードで定義し、`twenty auth login --url https://your-workspace.twenty.com`の後、`twenty app publish --private`で公開する手順が示されている。

## 変更履歴

- 2026-12-12: 初回登録

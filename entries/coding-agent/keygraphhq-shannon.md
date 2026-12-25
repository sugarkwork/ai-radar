---
name: "Shannon"
genre: "coding-agent"
url: "https://github.com/KeygraphHQ/shannon"
repo: "KeygraphHQ/shannon"
license: "AGPL-3.0"
stars: 55213
language: "TypeScript"
created: "2025-09-27"
updated: "2026-12-21"
forks: 6510
open_issues: 32
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 46
size_kb: 96308
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Venomz0_/status/2133268876745924686"]
fetched_at: "2026-12-25T18:04:39.745083+00:00"
---

# Shannon

## 出来ること

- WebアプリとそのAPIを対象に、ソースコードから攻撃経路を探し、ブラウザー自動化やコマンドラインツールを使って稼働中のアプリケーションへ実際の攻撃を試みる自律型AIペネトレーションテストエージェント。READMEでは、動作するPoCを得た脆弱性だけを最終レポートに含めると説明している。

## 目的・背景

- Keygraphは、年次などの定期的なペネトレーションテストの間に生じる検査の空白を埋め、ステージング環境やリリースに合わせた検査を開発工程へ組み込む用途を掲げている。READMEは人間のペネトレーションテスターを置き換えるものではなく、専門家と併用する位置付けとしている。

## 依存関係

- Docker（workerコンテナ用）、推奨npx実行方式ではNode.js 22以降、対応AIプロバイダーの認証情報が必要。READMEに挙げられたプロバイダーはAnthropic、OpenAI、xAI、AWS Bedrockおよびハーネスカタログ内の他プロバイダー。利用者がAPIキーを用意し、モデル通信はKeygraph経由ではないと説明されている。

## 実行条件

- READMEの推奨起動コマンドは `npx @keygraph/shannon@latest`。起動後の対話式ランチャーがセットアップと最初のテストを案内する。Docker、Node.js 22以降、AIプロバイダーの認証情報が前提。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Docker、Node.js 22以降、利用するAIプロバイダーの認証情報を用意する。2. `npx @keygraph/shannon@latest` を実行する。3. 対話式ランチャーの案内に従ってセットアップし、テスト対象とスキャンを設定する。対象に対して実際の攻撃を試みるツールなので、許可された環境だけを対象にする。

## 変更履歴

- 2026-12-25: 初回登録

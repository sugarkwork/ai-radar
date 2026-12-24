---
name: "Monid"
genre: "agent-framework"
url: "https://github.com/monid-ai/monid"
repo: "monid-ai/monid"
license: "MIT"
stars: 5433
language: "TypeScript"
created: "2026-08-26"
updated: "2026-12-24"
forks: 780
open_issues: 264
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5586
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/0xGky/status/2133856042274422872"]
fetched_at: "2026-12-24T05:42:30.231688+00:00"
---

# Monid

## 出来ること

- READMEによると、Monidは複数プロバイダーのツールを共通の接続層から扱う仕組みです。`discover`はタスクに応じてツール候補を並べ、各候補の価格、稼働状況、観測されたp50・p95レイテンシーと、より安価または適合する候補のヒントを返すと説明されています。READMEは2,000超のツールと72超のプロバイダーを挙げています。

## 目的・背景

- READMEでは、APIをコード内で特定ベンダーに固定せず、呼び出し時点でカタログから選ぶ仕組みとして説明されています。コネクターを宣言的に定義し、各エンドポイントの呼び出し方法、入力、出力、使用量の計上方法を記述する設計です。

## 依存関係

- READMEのQuickstartはDeno 2.xを要求しています。実際のエンドポイント実行には、利用するプロバイダーの認証情報が必要です。

## 実行条件

- READMEのQuickstartでは、リポジトリをcloneして`deno task check && deno task test`を実行する手順が示されています。実エンドポイントを実行する例では、プロバイダーのAPIキーを環境変数に設定して`deno task engine:run`を呼び出します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従う場合、Deno 2.xを用意し、リポジトリをcloneして`cd monid`の後に`deno task check && deno task test`を実行します。実エンドポイントを試すには、利用するプロバイダーの認証情報を環境変数に設定し、README記載の`deno task engine:run`コマンドを使います。

## 変更履歴

- 2026-12-24: 初回登録

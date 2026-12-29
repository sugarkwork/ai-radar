---
name: "jev-lint"
genre: "coding-agent"
url: "https://github.com/mizchi/jev-lint"
repo: "mizchi/jev-lint"
license: "MIT"
stars: 147
language: "TypeScript"
created: "2026-09-19"
updated: "2026-12-16"
forks: 8
open_issues: 5
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 59
size_kb: 6291
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明や評価結果は作者による記述。独立した実用性・再現性の確認は未実施。モデル判定時は対象コードがAPIへ送信される。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/GitTrend0x/status/2137541824734503287"]
fetched_at: "2026-12-29T01:47:52.516744+00:00"
---

# jev-lint

## 出来ること

- ast-grepのマッチャーで対象箇所を選び、Jevなどのモデルに自然言語のルールを質問して確率付きで判定する。READMEでは、名前と実体、コメントとコード、テストの主張と挙動などの矛盾を検査する用途を説明している。コンパイラや型チェッカーが判断する問題や、特定APIの知識が必要な欠陥は対象外としている。

## 目的・背景

- 型検査や通常のリンタでは見つけにくい、コードが自分自身について述べる主張と実際のコードの食い違いを検出するためのツール。READMEは、モデルが特定APIの知識を要する欠陥には弱いと説明している。

## 依存関係

- Node.js 24以上、Git作業ツリーが必要。モデル判定にはOPENROUTER_API_KEYまたはTYPESAFE_API_KEYが必要で、設定によってGEMINI_API_KEY、TYPESAFEAI_API_KEYも利用できる。READMEの例ではOpenRouterの無料Deciderモデルを使う場合もアカウントとAPIキーが必要。モデルに判定させるコードはAPIへ送信される。

## 実行条件

- 初回は `npx -y jev-lint --model openrouter:perplexity/pplx-decider-v1.3:free` または `npx -y jev-lint` で実行できる。APIキーなしでは `npx -y jev-lint --dry-run` で対象ファイルと候補ルールをプレビューできる。README記載の初回設定なしの実行では、追跡中のファイル名から最大64件を見てルールを提案し、最大3ファイルを検査する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 24以上とGit作業ツリーを用意し、READMEに記載されたAPIキーのいずれかを環境変数に設定して `npx -y jev-lint` を実行する。APIへ送る前に確認したい場合は `npx -y jev-lint check src --dry-run` を使う。

## 変更履歴

- 2026-12-29: 初回登録

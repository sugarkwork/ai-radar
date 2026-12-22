---
name: "decision-model-canary"
genre: "eval"
url: "https://github.com/markjacksonfishing/decision-model-canary"
repo: "markjacksonfishing/decision-model-canary"
license: "unknown"
stars: 2
language: "Python"
created: "2026-12-09"
updated: "2026-12-09"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 520
archived: false
flags: ["unverified"]
risk_notes: "READMEの測定結果は作者による2026-12-09の単回実行の報告で、独立に再現・検証されていません。ホスト型モデルは同じ名称でも変更される可能性があるとREADMEに記載されています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134280205610950672"]
fetched_at: "2026-12-21T20:13:12.922739+00:00"
---

# decision-model-canary

## 出来ること

- ホスト型の意思決定モデルに対し、長い入力中の既知の事実を読めるかを調べるカナリア検査と、正解確率が分かるトークン袋の問題で確率回答を評価するテストを提供します。READMEでは4モデルを同一入力で比較した結果を報告しています。

## 目的・背景

- 文章と型付き質問（yes/no、選択、スコア）を受け取り、文章ではなく確率を返す「decision model」の入力読み取りと確率回答を検査することが目的です。READMEは、長文の入力を読めることが長文推論能力を示すわけではないと限界を述べています。

## 依存関係

- Python 3、標準ライブラリのみで実行できるとREADMEに記載されています。charts.pyにはmatplotlibが必要です。モデル別の実行には各サービスのAPIキー等が必要です。

## 実行条件

- モデル別のAPI認証情報と、Cloudflare利用時はアカウントIDが必要です。大規模なスイープは多くの入力トークンを送信し、READMEによるとCloudflareの無料枠（1日10,000 neurons）ではClefの全実行に足りません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 例としてJevでは `export TYPESAFE_API_KEY=...` の後に `python3 jev.py smoke`、続いて `python3 jev.py canary sweep --sizes 500,2000,8000,24000,32000` を実行します。長文ヘッダーを使う場合は `JEV_LONG=1` を付けてスイープします。バッグ評価は `python3 jev.py bags run` と `python3 jev.py bags report` です。READMEにはOpenAIおよびCloudflare向けの同種の実行例もあります。

## 変更履歴

- 2026-12-22: 初回登録

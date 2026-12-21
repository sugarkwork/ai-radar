---
name: "Experiential"
genre: "model-serving"
url: "https://github.com/experientiallabs/experiential"
repo: "experientiallabs/experiential"
stars: 25038
forks: 393
open_issues: 237
size_kb: 133597
language: "Python"
created: "2026-06-24"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/RoundtableSpace/status/2134721747295633799"]
fetched_at: "2026-12-21T03:42:20.680893+00:00"
---

# Experiential

## 出来ること

- 公式READMEによると、Experientialはエージェントワークフロー向けのゲートウェイ兼ルーターです。ホスト型、BYOK、ローカルのモデルをOpenAI互換API経由で利用でき、ユーザーやエージェントごとのモデル利用・用途・支出を制御する機能や、本番トラフィックを基に品質・速度・コスト向けのルーターまたはモデルを作る機能を説明しています。これらはREADMEに記載された機能説明であり、独立した実測結果ではありません。

## 目的・背景

- エージェントが使うモデルへのアクセスと支出を管理し、トラフィックを基にルーティングやモデルを最適化するためのゲートウェイとして紹介されています。

## 依存関係

- ローカルゲートウェイの導入例は `pip install experiential` です。READMEでは `exp` の初回起動時にプロバイダー、モデル、推論 effort を選び、接続を保存すると説明しています。

## 実行条件

- READMEのローカルゲートウェイ例は `exp` で起動します。READMEはこの一般的な起動例のPythonバージョン要件を明記していません。別機能の `exp code` はNode.js 22.19以降、`exp capture` はmacOSおよびPython 3.13以降を要すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install experiential` を実行します。
2. `exp` を起動し、ウィザードでプロバイダーとモデルを選びます。公開エイリアス、identity、コマンド予算の既定値を確認し、発行された一度限りのキーを控えます。
3. `EXP_GATEWAY_KEY` にキーを設定し、READMEの例のようにOpenAI互換APIへ認証ヘッダーとモデル名を指定してリクエストします。README掲載のリクエストURLは非公開化されているため、ここでは補っていません。

## 変更履歴

- 2026-12-21: 初回登録

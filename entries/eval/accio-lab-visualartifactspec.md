---
name: "VisualArtifactSpec"
genre: "eval"
url: "https://github.com/Accio-Lab/VisualArtifactSpec"
repo: "Accio-Lab/VisualArtifactSpec"
license: "unknown"
stars: 7
language: "Python"
created: "2026-11-14"
updated: "2026-11-17"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 728
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク結果・評価手法の妥当性および手順の実行再現性は独立確認していない。README記載はプロジェクト側の説明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123295206799724719"]
fetched_at: "2026-12-24T20:22:11.069239+00:00"
---

# VisualArtifactSpec

## 出来ること

- READMEによると、プレゼンテーション、静止画、アニメーション・動画、Webインターフェースの計211タスクを対象に、仕様への適合度（Task Fulfillment）と成果物の品質・目的への適合性（Artifact Performance）を分けて評価する。Task Fulfillmentは要件と該当する機能性を確認し、Artifact Performanceは内容・構成・ビジュアル・提出状態を評価する。入力成果物は利用者側のエージェントで生成したものを用意する。

## 目的・背景

- 要件を満たしたかどうかと、成果物が対象者・目的・媒体にどれだけ適しているかを分離し、成果物ファミリーをまたいで診断可能な評価を行うためのベンチマークと説明されている。

## 依存関係

- README記載のホストパッケージはPython標準ライブラリのみを使用する。データ取得にはHugging Face CLIが必要。Judge実行にはResponses互換エンドポイント、関数呼び出し・画像ツール出力・ステートレスな推論継続に対応するビジョン対応モデルが必要とされる。

## 実行条件

- READMEではPython 3.11以降と稼働中のDocker daemonを要求している。Judgeの設定例はAPIキー、ベースURL、モデル名、推論強度を環境変数に設定して実行する形式。データ取得はアクセス条件によりHugging Face認証が必要な場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の流れは、`pip install -e .`で導入し、`docker build -t vas-judge:local -f sandbox/Dockerfile .`でJudgeイメージを作成、Hugging Face CLIで固定revisionのデータを取得して`vas-bench validate --data .cache/dataset/data`を実行する。その後、各タスクIDの`submissions/TASK_ID/artifact/`に成果物を置き、Judge用環境変数を設定して`vas-bench judge --data .cache/dataset/data --artifacts submissions --output results --workers 6`を実行する。手順の実行・再現性は未確認。

## 変更履歴

- 2026-12-24: 初回登録

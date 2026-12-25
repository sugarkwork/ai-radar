---
name: "DGX Spark上で動かすマルチモーダルAI制作スタックの参照レシピ"
genre: "model-serving"
url: "https://github.com/Digital-Peak-AI/dgx-spark-multimodal-stack"
repo: "Digital-Peak-AI/dgx-spark-multimodal-stack"
license: "unknown"
stars: 33
language: "Python"
created: "2026-12-15"
updated: "2026-12-19"
forks: 3
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 108
archived: false
flags: ["unverified"]
risk_notes: "記載された性能値は運用者の環境での報告であり、独立実測ではない。READMEは共有メモリ構成の完全なセットアップについてクリーンな環境での試験が未実施と明記している。リポジトリのライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133411925295784044"]
fetched_at: "2026-12-25T09:53:07.403345+00:00"
---

# DGX Spark上で動かすマルチモーダルAI制作スタックの参照レシピ

## 出来ること

- DGX Sparkの共有メモリ上で、言語モデル、画像生成、音声認識・合成、FastH3 Omni動画生成、Hermesエージェントを連携させる構成を解説する。READMEにはサービスの起動順、メモリ・ルーティング設定、Hermes用設定例、ジョブYAML、ランチャー、キューの案内がある。Python 3.11以降でモデル構成と必要容量をオフライン表示するコマンド、および稼働中のローカルサービスに接続してテキストや画像を生成する例も掲載。

## 目的・背景

- 作者は、DGX Spark 1台で複数のAIサービスを共有メモリ上に協調させる参照レシピとして、構成と運用者の測定結果を記録している。READMEは言語処理中に動画レンダリングを行う場合の性能低下や、メモリ圧迫の観測例も示し、同時運用時のスケジューリング判断に役立つ情報を提供する。性能値は作者側の報告であり、別環境での再現性は確認されていない。

## 依存関係

- README記載の例はPython 3.11以降を要求する。構成にはHermes v0.21.7、veloGB10、FastH3 Omni、Qwen系モデル、ffmpeg等が関係するが、モデル重みや認証情報などはリポジトリに含まれない。各サービスやモデルの導入条件はリンク先のレシピ・設定資料で確認が必要。

## 実行条件

- READMEはNVIDIA DGX Sparkの121.6 GiB unified memory構成を参照機としている。全サービスの完全なクリーン環境セットアップは未テストと明記。Python 3.11以降のプレビュー用コマンドはオフラインで実行できる。実例コマンドで画像生成を行うには、ローカルの10994番・1234番ポートで互換サービスが稼働している必要がある。

対応言語: 言語モデルが生成する自然言語の対応範囲はREADMEで特定されていない。（出典: https://github.com/Digital-Peak-AI/dgx-spark-multimodal-stack）
日本語対応: 日本語の入出力対応はREADMEでは明記されていないため不明。（出典: https://github.com/Digital-Peak-AI/dgx-spark-multimodal-stack）

## 最短手順

- リポジトリのルートで `python3 models.py image`、`python3 models.py llm-velo`、`python3 models.py h3-omni` を実行すると、共有プロファイルのファイルと必要容量をプレビューできる。互換サービスがローカルの10994番・1234番ポートで稼働している場合は `python3 example.py --image` で例を実行し、見出しと `outputs/cover.png` を生成する。テキストのみの場合は `--image` を省略する。

## 変更履歴

- 2026-12-25: 初回登録

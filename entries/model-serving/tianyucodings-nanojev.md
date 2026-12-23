---
name: "NanoJev"
genre: "model-serving"
url: "https://github.com/TianyuCodings/NanoJev"
repo: "TianyuCodings/NanoJev"
stars: 2627
forks: 269
open_issues: 9
size_kb: 64045
language: "Python"
created: "2026-09-17"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 6
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2135729875768025555"]
fetched_at: "2026-12-23T22:26:25.321253+00:00"
---

# NanoJev

## 出来ること

- READMEによると、Qwen3-0.6Bを基盤に、状態・質問・候補から確率を直接出力する。複数の判断を並列処理し、2〜255候補の選択、真偽の確率推定、2〜10段階のスコア推定に対応する。推論サービスはモデルを一度ロードして再利用する。性能値は作者の報告であり、独立実測は未確認。

## 目的・背景

- 回答トークンの逐次生成を省き、候補ごとの確率を使って判断するモデルの実装。READMEではChoiceに集合注意とsoftmax、Booleanにsigmoidを使用すると説明している。

## 依存関係

- Python、Git、pipを使用する。requirements-toy.txtの依存パッケージとhuggingface_hubをインストールする。個別の依存バージョンは添付READMEでは不明。

## 実行条件

- 推論サービスの起動例はCUDA環境を前提とする。モデルとデータはunified-games-v1を指定して取得する。READMEによれば両方ともログイン不要。必要なGPUメモリ量とOS別の要件は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、git clone https://github.com/TianyuCodings/NanoJev.git で取得し、cd NanoJev の後、python -m pip install -r requirements-toy.txt huggingface_hub を実行する。
README掲載のsnapshot_download例でモデルとデータをrevision="unified-games-v1"として取得する。配置先はそれぞれcheckpoints/NanoJev-unifiedとdata/NanoJev-unified。
CUDA環境で python scripts/serve_decisions.py --checkpoint-dir checkpoints/NanoJev-unified --web-root web --port 8765 --disable-native-triton を実行する。

## 変更履歴

- 2026-12-23: 初回登録

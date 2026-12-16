---
name: "basal"
genre: "model-serving"
url: "https://github.com/rkinas/basal"
repo: "rkinas/basal"
license: "Apache-2.0"
stars: 388
language: "Python"
created: "2026-09-26"
updated: "2026-12-14"
forks: 47
open_issues: 25
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 18326
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ai_hakase_/status/2121742738320142819"]
fetched_at: "2026-12-16T15:41:20.664432+00:00"
---

# basal

## 出来ること

- READMEでは、状態（文章、文書、ケースファイル、取得した文章など）と型付きの質問を入力し、選択肢ごとの確率を返す推論エンジンとして説明されている。チケットや文書の振り分け、ルール・ポリシー確認、長文への質問、RAGの判断、エージェントの次の行動選択などが用途として挙げられている。これらはREADMEの説明であり、独立した性能検証ではない。

## 目的・背景

- READMEによると、文章を生成するチャットボットではなく、指定された選択肢から状態についての判定を行うモデルを提供する。basal-cortex、basal-3.0、basal-omni-2.0などのモデル群を扱う。READMEはbasal-cortex系をポーランド語と英語向けと説明している。

## 依存関係

- README記載のNVIDIA GPU手順はCUDA 12.8以降対応ドライバー、Python 3.10〜3.13、PyTorch 2.11.0とbasal-engine[fp8]を使用する。Apple Silicon手順はmacOSとネイティブarm64のPython 3.11〜3.13、basal-engine[mlx]を使用する。Docker手順はNVIDIA GPUとNVIDIA Container Toolkitが必要。

## 実行条件

- NVIDIA GPU、Docker、Apple Silicon向けの導入・起動例がREADMEに掲載されている。既定の例はbasal-3.0-miniをポート8000で起動する。初回起動時にモデルをダウンロードし、fastモードではコンパイルに数分かかるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- NVIDIA GPUの場合、Python 3.10〜3.13の新しい仮想環境で `pip install torch==2.11.0 --index-url https://download.pytorch.org/whl/cu128`、次に `pip install "basal-engine[fp8]"` を実行し、`basal-serve --model Remek/basal-3.0-mini --mode fast --llama-graph on --template-prefix off` で起動する。READMEには起動後に `localhost:8000/v1/systemone` へcurlで状態と質問を送る例もある。

## 変更履歴

- 2026-12-16: 初回登録

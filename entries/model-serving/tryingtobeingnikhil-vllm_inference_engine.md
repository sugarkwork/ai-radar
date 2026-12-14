---
name: "PageServe"
genre: "model-serving"
url: "https://github.com/TryingtobeingNikhil/vLLM_Inference_Engine"
repo: "TryingtobeingNikhil/vLLM_Inference_Engine"
license: "unknown"
stars: 133
language: "Python"
created: "2026-06-22"
updated: "2026-10-04"
forks: 11
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 16
size_kb: 1742
archived: false
flags: ["unverified"]
risk_notes: "投稿にある計測項目（TTFT、ITL/TPOT、スループット）や学習上の効果は投稿者の提案・説明です。独立した実用性や再現性は未確認です。README記載の対応環境・機能も、この確認では実機検証していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/GonnabeNikhil/status/2132083480960118906"]
fetched_at: "2026-12-14T07:37:36.131146+00:00"
---

# PageServe

## 出来ること

- READMEはPageServeをPyTorch製LLM推論エンジンとして説明し、連続バッチ処理、ページ化KVキャッシュ、チャンク化prefill、prefix caching、preemption、speculative decoding、ストリーミングAPIを機能として挙げています。READMEによるとAPIはネイティブの`/generate`とOpenAI互換の`/v1/completions`です。これらはREADME上の説明であり、実機動作は未確認です。

## 目的・背景

- 投稿者は、LLM推論やAIシステムを学ぶプロジェクトとして、小さなopen-weightモデルから推論システムを自作することを提案しています。手順として、prefill/decode、テンソル、attention、KV cache、GPU実行を追い、単純な生成サーバーを作り、その後バッチ処理を追加してTTFT、ITL/TPOT、スループットを計測する流れを記載しています。これは投稿者の提案で、学習効果や計測結果の独立検証ではありません。

## 依存関係

- README記載の要件はPython 3.10以上、PyTorch 2.3以上、FastAPI 0.110以上、Transformers 4.51から5.xです。

## 実行条件

- READMEのQuick startはリポジトリをcloneし、仮想環境を作成して`pip install -r requirements.txt`を実行する手順です。例では`MODEL_NAME=Qwen/Qwen2.5-0.5B-Instruct python -m uvicorn inference_engine.server.app_v2:app --port 8001`で起動し、`curl`で`/generate`へリクエストします。READMEはCUDA（T4/L4/A100）、Apple MPS、CPUで動作すると記載していますが、実機確認はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの最短起動例: `git clone https://github.com/TryingtobeingNikhil/vLLM_Inference_Engine.git`、`cd vLLM_Inference_Engine`、`python -m venv .venv`、仮想環境を有効化し、`pip install -r requirements.txt`。続けてREADME記載のMODEL_NAME付きuvicornコマンドでサーバーを起動し、`curl`で`/generate`を呼び出します。

## 変更履歴

- 2026-12-14: 初回登録

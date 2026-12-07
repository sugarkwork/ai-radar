---
name: "Lux（PHOTON-R）"
genre: "model-serving"
url: "https://github.com/Altena-Works/Lux"
license: "unknown"
repo: "Altena-Works/Lux"
stars: 30
forks: 8
open_issues: 0
size_kb: 15670
language: "Python"
created: "2026-12-07"
updated: "2026-12-07"
archived: false
commits_30d: 24
commits_90d: 24
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/4ltena/status/2129838178899206555"]
fetched_at: "2026-12-07T19:38:15.039656+00:00"
---

# Lux（PHOTON-R）

## 出来ること

- READMEによると、学習済みTransformerやGGUFモデルのベース重みを凍結したまま、階層型KV圧縮、動的Raw復元、CUDAGraphデコードを行う推論エンジンです。GGUFおよび分割HF Safetensorsからの推論、GGUF解析・変換、HuggingFaceモデルへの可逆アタッチなどを説明しています。

## 目的・背景

- READMEでは、富士通の階層型アーキテクチャPHOTONおよびkmizu/photon-pluginの設計を出発点とし、v0.xはPythonで実装、v1.0では推論ランタイムをRustで書き換える予定としています。

## 依存関係

- README記載の導入要件はPython 3.10以上です。コア機能は `pip install -e ".[dev]"`、GPU推論とHuggingFaceモデル校正は `pip install -e ".[gpu,dev]"` で導入する手順です。

## 実行条件

- READMEではCLIの既定デバイスをCPUとし、GPU利用時は `--device cuda --confirm-gpu` を明示する例を掲載しています。CUDA利用時の詳細な対応GPUや必要なPyTorch/CUDAバージョンは、このREADME抜粋では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の例では、Python 3.10以上の仮想環境を作成し、CPU向けは `pip install -e ".[dev]"`、GPU向けは `pip install -e ".[gpu,dev]"` を実行します。導入後は `lux info` で対応モデルプロファイルを表示できます。READMEには `lux benchmark-cpu --steps 12` によるCPU動作確認例と、GGUF推論例もあります。

## 変更履歴

- 2026-12-07: 初回登録

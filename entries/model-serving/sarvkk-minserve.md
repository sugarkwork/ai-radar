---
name: "minserve"
genre: "model-serving"
url: "https://github.com/sarvkk/minserve"
flags: ["unverified"]
risk_notes: "速度とvLLM比較はREADMEに記載された作者側の測定値で、独立した再測定は未確認。READMEではGPU測定環境をGoogle ColabのL4またはA100-80GBとしている。"
repo: "sarvkk/minserve"
stars: 1
forks: 0
open_issues: 0
size_kb: 331
language: "Python"
created: "2026-12-18"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136810195947053427"]
fetched_at: "2026-12-26T15:47:41.287350+00:00"
---

# minserve

## 出来ること

- PythonとTritonで実装されたLLMサービングエンジン。READMEではQwen2、Qwen2.5、Qwen3のチェックポイントに対応すると説明している。PagedAttention、Radix-treeによるprefix reuse、continuous batching、CUDA Graph、W4A16量子化、KV cacheのFP8/INT8量子化、投機的デコードなどを掲載。OpenAI互換HTTPサーバーとPython APIの案内もある。

## 目的・背景

- READMEによると、PythonとTritonで推論エンジンを一から実装し、CPUでのテストとNVIDIA GPUでのベンチマークを行うプロジェクト。README記載のベンチマークではQwen2.5-3B-Instructを使い、vLLM 0.35.0と比較している。数値はリポジトリ作者の報告である。

## 依存関係

- READMEのQuick startはuvを使い、cpu、dev、serverの各extraを指定して依存関係を同期する。GPUベンチマークにはNVIDIA L4またはA100-80GBの環境が記載されている。

## 実行条件

- README記載のGPU測定環境はGoogle Colab上のNVIDIA L4（24 GB）またはNVIDIA A100-SXM4-80GB。FP8 KV cacheはsm >= 8.9、INT8 KV cacheは全CUDA GPU向けと説明されている。CPUでユニットテストとパリティテストを実行できる旨もREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのREADMEにあるQuick startに従い、`uv sync --extra cpu --extra dev --extra server`で依存関係を同期する。続けて`uv run pytest -v`でテストを実行し、GPU環境では`uv run python -m benchmarks.roofline_report --model qwen2.5-3b --gpu L4`でレポートを実行する。HTTPサーバーとColab GPUベンチマークの手順はREADMEから`docs/how-to-run.md`に案内されている。

## 変更履歴

- 2026-12-26: 初回登録

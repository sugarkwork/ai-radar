---
name: "Halocline"
genre: "model-serving"
url: "https://github.com/T-Crypt/halocline"
repo: "T-Crypt/halocline"
flags: ["unverified"]
risk_notes: "README記載の性能・品質数値や動作説明は作者側の報告で、独立した実機検証は未確認です。"
stars: 65
forks: 7
open_issues: 33
size_kb: 43318
language: "C++"
created: "2026-11-16"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2122963730124149008"]
fetched_at: "2026-12-23T20:29:59.007398+00:00"
---

# Halocline

## 出来ること

- READMEによると、NVIDIA Ada世代（compute capability 8.9）のGPU上でQwen4系モデルを推論するエンジンです。疎モデル向けと密モデル向けの実行経路があり、OpenAI Chat Completions / Responses APIとAnthropic Messages API、ストリーミング、ツール呼び出しに対応すると説明されています。チャットUIはなく、統計ページがあります。

## 目的・背景

- READMEは、圧縮重みでのモデル出力とBF16出力との差を測定し、圧縮の各段階のコストを記録する推論エンジンとして説明しています。品質評価例としてQwen3.8-27Bの平均KLD 0.00582、top-1 96.67%を掲載していますが、これはREADME記載の作者側の測定報告です。

## 依存関係

- README記載: Linux x86-64、CUDA Toolkit、NVIDIA Ada GPU（compute capability 8.9）。ビルド手順ではCMake、Ninja、Python仮想環境とrequirements.txtを使います。

## 実行条件

- READMEでは基準環境をRTX 4090（24 GB VRAM）、64 GB RAM、NVMe、Linux x86-64として案内しています。Flash-Next用パックには最大41 GiBのページロックRAMが必要と説明されています。WindowsはWSL2上で同じLinuxビルドを実行する実験的な設定とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順概要: 1) `nvidia-smi --query-gpu=name,compute_cap --format=csv` でcompute capability 8.9を確認。2) `cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=89 -DBUILD_TESTING=ON` と `ninja -C build` でビルドし、`.venv`を作成してrequirements.txtを導入。3) CPU/GPUのctestとPython unittestを実行。4) README指定のGGUFとmmprojを取得し、`tools/convert/convert.py`で`.halo`へ変換、`gguf_qwen35.py verify`で照合。5) 指定KLD基準データで`halocline-bench`を実行。6) `build/bin/halocline serve ... --host 127.0.0.1 --port 8093 --spec 8 --long-context --vision dynamic`で起動。具体的な引数と取得先はREADMEのQuick startを参照。

## 変更履歴

- 2026-12-23: 初回登録

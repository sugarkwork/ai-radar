---
name: "Moshi"
genre: "tts-audio"
url: "https://github.com/kyutai-labs/moshi"
repo: "kyutai-labs/moshi"
flags: ["unverified"]
risk_notes: "unverified。実機での実用性・再現性は未確認。遅延値は作者の報告。Windowsは公式サポート対象外。"
stars: 11728
forks: 1089
open_issues: 104
size_kb: 5099
language: "Python"
created: "2024-08-07"
updated: "2026-09-09"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/replay_0x/status/2121579667412877816"]
fetched_at: "2026-12-21T08:21:57.447572+00:00"
---

# Moshi

## 出来ること

- 音声入力と音声出力を並行処理する全二重の音声対話。PyTorch、MLX、Rustの推論実装を提供する。作者はL4 GPUで最短200msの遅延を報告している。

## 目的・背景

- Moshiは利用者とモデルの音声を別ストリームとして扱い、Mimi音声コーデックとテキストトークンの予測を組み合わせる。

## 依存関係

- Python 3.10以上、推奨3.12。PyTorch版は大容量GPUを要求する。MLX版はrustymimiに依存し、Python 3.12以外ではRustツールチェーンが必要になる場合がある。Rust版のGPU対応ビルドにはCUDAとnvccが必要。

## 実行条件

- READMEではPyTorch版に24GBのGPUメモリを示す。MLX版はMacBook Pro M3でテスト済みと作者が記載。Windowsは公式サポートなし。コードのライセンスはApache-2.0、公開モデルはCC-BY 4.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PyTorch版は `pip install -U moshi` を実行し、`python -m moshi.server` で起動する。ブラウザでlocalhost:8998を開く。モデル指定には `--hf-repo kyutai/moshika-pytorch-bf16` を使用できる。遠隔GPUの場合はREADMEにあるSSHポート転送または `--gradio-tunnel` を検討する。トンネルは米国経由になると作者が記載。

## 変更履歴

- 2026-12-22: 初回登録

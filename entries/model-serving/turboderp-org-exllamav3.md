---
name: "ExLlamaV3"
genre: "model-serving"
url: "https://github.com/turboderp-org/exllamav3"
flags: ["unverified"]
risk_notes: "投稿にあるQwen4-35B-A3Bの速度値とMTP使用時の値は、添付READMEでは確認できず独立検証も未確認。Strix HaloはREADMEのRDNA対応範囲に入るが、当該GPUでの動作確認は未確認。"
repo: "turboderp-org/exllamav3"
stars: 2036
forks: 393
open_issues: 165
size_kb: 13865
language: "Python"
created: "2025-04-06"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2135340255670616292"]
fetched_at: "2026-12-22T19:04:27.144064+00:00"
---

# ExLlamaV3

## 出来ること

- 公式READMEによると、ExLlamaV3はNVIDIA CUDAまたはAMD ROCm対応GPUでローカルLLMを推論するライブラリ。量子化、テンソル並列・エキスパート並列、CPUオフロード、連続・動的バッチ処理、投機的デコード、マルチモーダルに対応する。READMEは大規模MoEモデルを限られたGPUリソースで実行するためのCPUオフロードも説明している。

## 目的・背景

- 現代のコンシューマー向けGPUでローカルLLMを動かすための推論ライブラリ。

## 依存関係

- PyTorchが必要。README記載の導入例ではAMD版にROCm対応PyTorchとGPUごとのdevice packageを使用する。PyPI版には事前ビルド済み拡張が含まれず、CUDA ToolkitまたはROCm SDKとビルド用前提条件が必要。

## 実行条件

- READMEではAMDはLinux上のROCmに対応し、RDNA（gfx10）以降が対象。カーネルがwave32を要求するためCDNA（Instinct）は非対応と明記されている。PyTorchはCUDA 12.4以降またはROCm 10.0以降の適切な版を先に用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのAMD向けwheel手順では、まず `pip install rocm-bootstrap` を実行し、`rocm-bootstrap-detect -u` で検出したGPUに対応するdevice packageを含めてAMDの配布元からROCm版PyTorchを導入する。その後、PyTorch/ROCm版と一致するExLlamaV3のROCm wheelをインストールする。wheelのPython版、OS、Torch版、ROCm版を環境に合わせる。READMEはソース導入手順も掲載している。

## 変更履歴

- 2026-12-22: 初回登録

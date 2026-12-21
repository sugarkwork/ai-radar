---
name: "VRAMShare"
genre: "model-serving"
url: "https://github.com/Cinderella-Man/vramshare"
flags: ["unverified"]
risk_notes: "unverified。性能値は作者の測定報告であり、実用・再現性は未確認。GPU構成、PCIe接続、処理内容によって効果が変わる。"
repo: "Cinderella-Man/vramshare"
stars: 353
forks: 34
open_issues: 2
size_kb: 17974
language: "C++"
created: "2026-11-25"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/OLDPANN/status/2134662498578206861"]
fetched_at: "2026-12-21T06:12:37.840790+00:00"
---

# VRAMShare

## 出来ること

- Linux上で異世代のNVIDIA GPUやNVIDIAとAMD Radeon／Intel Arcの組み合わせによるGPU間メモリ転送を扱う。作者はllama.cpp、PyTorch、vLLMでの利用を報告している。

## 目的・背景

- GPU間のデータ転送がシステムRAMを経由する構成で、直接転送を利用して転送時間を減らすことを目指す。作者によれば、複数世代のGPU、CPUソケットをまたぐ構成、チップセット配下のGPUなどでは性能が低下する場合もある。

## 依存関係

- NVIDIAのLinuxドライバー変更を利用し、RadeonまたはArcでは小さなLinuxモジュールを使用する。用途に応じてllama.cpp、PyTorch、vLLMなどを使用する。

## 実行条件

- ネイティブLinux専用。WindowsとWSL2は非対応。READMEはUbuntu 26.04のデュアルブートを案内している。NVIDIAとIntel Arcの組み合わせにはAMD CPUが必要とされる。GPUスロットの接続経路によって転送速度が制限される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GPUの組み合わせに応じてREADMEから docs/amd.md、docs/arc.md、docs/intel.md を選ぶ。
2. セットアップページ https://cinderella-man.github.io/vramshare/ で構成について回答する。
3. 表示されたメッセージをローカルのClaude CodeやCodexなどに渡し、構成確認と作業計画の提示を受ける。
4. BIOS操作と各再起動の前に内容を確認する。

## 変更履歴

- 2026-12-21: 初回登録

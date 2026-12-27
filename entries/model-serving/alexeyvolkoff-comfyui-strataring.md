---
name: "ComfyUI-StrataRing"
genre: "model-serving"
url: "https://github.com/alexeyvolkoff/ComfyUI-StrataRing"
repo: "alexeyvolkoff/ComfyUI-StrataRing"
license: "unknown"
stars: 43
language: "Python"
created: "2026-12-08"
updated: "2026-12-23"
forks: 8
open_issues: 0
commits_30d: 55
commit_cadence: "daily"
commits_90d: 55
size_kb: 7349
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・VRAM・DMA隠蔽率などは作者による報告で、独立した実測ではありません。掲載手順・数値の実用性や再現性は未確認です。ライセンスは取得情報で不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/sep_is_heim/status/2131665753573388308"]
fetched_at: "2026-12-27T11:26:38.695670+00:00"
---

# ComfyUI-StrataRing

## 出来ること

- READMEによると、ComfyUIで大きなBF16 DiTモデルをGPU VRAMより大きい状態で実行するための「StrataRing Offload」ノードを提供します。READMEは、連続したpinned host buffer、2スロットのGPU ring buffer、PCIe先読み、LoRA適用、ComfyUI DynamicVRAMとの併用を説明しています。

## 目的・背景

- READMEは、VRAMに収まらないBF16モデルを扱う際の量子化と従来のオフロード方式の課題に対し、転送をまとめて計算と重ねる方式を採ると説明しています。

## 依存関係

- README記載のベンチマーク環境はUbuntu 24.04、PyTorch 2.13、CUDA 13.0、ComfyUIです。対応環境全体の依存条件は、提示されたREADME本文からは確定できません。

## 実行条件

- READMEのベンチマークはRTX 5070 12 GB、システムRAM 96 GB、PCIe x8接続のeGPU環境などで実施したと作者が記載しています。投稿者はMiniMax-H3 BF16をメインメモリ48 GBで動かそうとして失敗したと述べていますが、この投稿だけから一般的な必要メモリ量は判断できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明では、ComfyUIワークフローで「StrataRing Offload」ノードをKSamplerの直前に配置します。具体的な導入手順や設定値は、提示されたREADME本文では確認できません。

## 変更履歴

- 2026-12-27: 初回登録

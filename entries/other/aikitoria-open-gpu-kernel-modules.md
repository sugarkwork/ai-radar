---
name: "NVIDIA Open GPU Kernel Modules P2Pパッチ"
genre: "other"
url: "https://github.com/aikitoria/open-gpu-kernel-modules"
flags: ["unverified"]
risk_notes: "READMEはIOMMU passthroughでDMA分離が失われるため、信頼できないデバイスでは使わないよう警告している。ライセンスは確認できていない。README掲載の帯域測定値は作者が示したサンプルで、独立実測ではない。 GitHub APIでライセンスを確認できていません。"
repo: "aikitoria/open-gpu-kernel-modules"
stars: 806
forks: 90
open_issues: 3
size_kb: 168915
language: "C"
created: "2024-10-14"
updated: "2026-12-05"
archived: false
license: "unknown"
commits_30d: 5
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2133081196879892497"]
fetched_at: "2026-12-26T06:53:11.963996+00:00"
---

# NVIDIA Open GPU Kernel Modules P2Pパッチ

## 出来ること

- READMEによると、NVIDIAのカーネルモジュールをパッチし、PCIe BAR1またはNVLink経由のGPU間転送を可能にする。RTX 30、40、50シリーズを対象とし、世代が異なるGPU間では追加のlibcudaパッチが必要。

## 目的・背景

- GPU世代をまたぐP2P通信を扱うためのリポジトリ。READMEは、PCIe BAR1を介して別GPUがGPUメモリを読み書きする仕組みを説明している。

## 依存関係

- README記載の条件は、NVIDIA 620.85.02ドライバー、Resizable BAR、十分なBAR1 aperture、IOMMU passthrough。PCIe P2Pでは各GPUにResizable BARが必要。混在世代のP2Pにはシステムのlibcudaへの追加パッチも必要。

## 実行条件

- READMEはRTX 30/40/50シリーズを対象としている。PCIe BAR1経路ではIOMMUをpassthroughに設定する必要があり、コンシューマー向けTuring（RTX 20シリーズ）は非対応。NVLink対応ペアではNVLinkを使用し、それ以外はPCIe BAR1を使用すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) ファームウェアでAbove 4G DecodingとResizable BARを有効化。2) `/etc/default/grub` の `GRUB_CMDLINE_LINUX_DEFAULT` にAMD環境では `amd_iommu=on iommu=pt`、Intel環境では `intel_iommu=on iommu=pt` を追加し、`sudo update-grub` を実行。3) NVIDIA 620.85.02ドライバーをインストール。4) リポジトリで `./install.sh` を実行。5) 混在世代の場合は、libcudaをバックアップして `patch-libcuda-p2p.py` を実行。6) 再起動。

## 変更履歴

- 2026-12-26: 初回登録

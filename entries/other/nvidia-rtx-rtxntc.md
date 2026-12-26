---
name: "NVIDIA RTX Neural Texture Compression SDK (NTC)"
genre: "other"
url: "https://github.com/NVIDIA-RTX/RTXNTC"
repo: "NVIDIA-RTX/RTXNTC"
license: "unknown"
stars: 740
language: "C++"
created: "2025-01-21"
updated: "2026-11-04"
forks: 53
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 1875
archived: false
flags: ["unverified"]
risk_notes: "READMEの例では2K素材（ミップマップ除外）がBCnで12 MB、NTCで2.5 MB。Inference on Loadでは転送後にBCnへ展開するためVRAMは12 MB、Inference on Sampleでは2.5 MBと説明されている。圧縮率・画質・性能は素材、設定、GPU、実装条件に依存し、個別環境での再現性は未確認。Direct3D 12のLinAlg/Cooperative Vector経路はREADMEでプレビュー依存・出荷禁止とされる。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136643157592817728"]
fetched_at: "2026-12-26T08:15:49.730533+00:00"
---

# NVIDIA RTX Neural Texture Compression SDK (NTC)

## 出来ること

- 単一マテリアルのPBRテクスチャを最大16チャンネルまでまとめて圧縮し、保存したlatent featuresと小型デコーダーの重みからテクスチャ色を復元する。READMEはシェーダー上での推論、Inference on LoadでのBCnへの展開、Sampler Feedbackを使うInference on Feedbackを説明している。

## 目的・背景

- 相関するテクスチャチャンネルをまとめて扱い、個別のブロック圧縮と比べてデータ量を抑える選択肢を提供する。READMEの2K例では、ミップマップを除きBCnの12 MBに対してNTC圧縮データは2.5 MB。Inference on LoadはVRAM上でBCn相当の12 MB、Inference on Sampleは2.5 MBと記載されている。

## 依存関係

- READMEは、Direct3D 12のLinAlg経路にMicrosoft DirectX 12 Agility SDKのpreview 1.722.0、Windows Developer Mode、NVIDIAのプレビューGPUドライバー620.12以降を要求すると記載。`--no-coopVec`はDP4a/整数演算フォールバックを使う。Vulkanでは`VK_NV_cooperative_vector`経路が案内されている。

## 実行条件

- READMEによると、フォールバックを含むDX12推論コードは少なくともDirect3D 12 Shader Model 6対応環境で実行可能。Ada/Blackwell世代GPUではCooperative Vectorによる推論スループット向上が説明されている。DX12 LinAlg経路はテスト目的で、製品出荷に使用しないよう明記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick StartはBuild Guideに従ってSDKをビルドし、NTC Explorer Guideでlatent shapeやテクスチャセットを試す流れを案内している。

## 変更履歴

- 2026-12-26: 初回登録

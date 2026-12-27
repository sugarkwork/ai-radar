---
name: "ComfyUI-QwenImage21-PixelHead"
genre: "image-gen"
url: "https://github.com/Wither033/ComfyUI-QwenImage21-PixelHead"
repo: "Wither033/ComfyUI-QwenImage21-PixelHead"
license: "MIT"
stars: 9
language: "Python"
created: "2026-11-22"
updated: "2026-11-26"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 16
size_kb: 27467
archived: false
flags: ["unverified"]
risk_notes: "速度・画質・VRAMの数値はREADMEに記載された作者測定で、独立実測は未確認。投稿のA100測定値とREADMEの測定条件（NVIDIA L4等）は異なるため、投稿値を本リポジトリのREADMEで裏付けたものとして扱わない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2124981145653903847"]
fetched_at: "2026-12-27T18:07:12.262326+00:00"
---

# ComfyUI-QwenImage21-PixelHead

## 出来ること

- Qwen-Image 2.1向けComfyUIカスタムノード。READMEによると、PixelHeadチェックポイントを使ってサンプリング後の画像デコードを行い、4チャンネルRGBA出力やタイル処理に対応する。v0.1、v0.2、v0.3のチェックポイントを単一ローダーで判別すると説明されている。

## 目的・背景

- READMEは、デコード末尾で644.2 MiBの64チャンネルWanVAEデコーダーを置き換える用途として説明している。速度、VRAM、画質に関する数値はREADME内の作者報告であり、独立検証結果ではない。

## 依存関係

- ComfyUIと本カスタムノードが必要。v0.3重みの読み込みにはノードv1.3.0以降が必要とREADMEに記載。PixelHead重みは別途配布先から取得して所定のモデルディレクトリへ配置する。

## 実行条件

- READMEにはNVIDIA L4での測定例が記載されているが、一般的な最低GPU・メモリ要件は確認できない。対応するQwen-Image 2.1の利用を前提とする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI Manager、`comfy node install comfyui-qwenimage21-pixelhead`、またはGitでカスタムノードを導入する。2. 使用するPixelHead重みをHugging Faceの配布先から取得し、`ComfyUI/models/pixel_heads/`または`ComfyUI/models/vae/`へ置く。3. README掲載の例のように、モデルへPixel Head Tapを接続し、サンプリング後のLATENTとPixel Decodeノードをつないでデコードする。v0.3重みにはノードv1.3.0以降を使う。

## 変更履歴

- 2026-12-27: 初回登録

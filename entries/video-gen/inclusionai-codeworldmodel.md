---
name: "Code World Model 2.0 / Invoker-Render"
genre: "video-gen"
url: "https://github.com/inclusionAI/CodeWorldModel"
flags: ["unverified"]
risk_notes: "READMEでは推論にLinux、Python 3.11または3.12、NVIDIA CUDA、および単一ノード上の96 GiB以上のGPU 8基が必要とされている。モデル等のダウンロード総量は約216 GBで、MiniMax-H3とStreamRender-H3には各配布ページでCommunity Licenseへの同意が必要と記載されている。READMEのデモや性能評価は独立実測ではない。"
repo: "inclusionAI/CodeWorldModel"
stars: 553
forks: 10
open_issues: 7
size_kb: 359529
language: "Python"
created: "2026-11-11"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 11
commits_90d: 12
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123340508949061916"]
fetched_at: "2026-12-24T23:37:12.629659+00:00"
---

# Code World Model 2.0 / Invoker-Render

## 出来ること

- Invoker-Renderは、構造プロキシ動画、外観参照画像1枚、テキストを入力として動画をレンダリングする。READMEによると、プロキシはカメラ経路・シーン配置・物体の動きを指定し、セマンティックマップ、疎な3Dボックス、対象マスク、シェーディング済み形状など詳細度の異なる形式を扱う。オフライン生成と、4 denoising stepsで動作する因果ストリーミングモデルを提供する。

## 目的・背景

- 上流のエンジンがワールド状態を保持し、視覚プロキシを介して動画モデルにレンダリングを渡す構成。READMEは、プロキシをカメラ経路、シーン構成、対象の動きを固定する構造動画として説明している。学習方法・データ・評価の詳細は技術レポートに案内されている。

## 依存関係

- 推論コードはMiniMax-H3、SGLang、SGLang-Omniを基盤とする。推論にはInvoker-Render DiT、MiniMax-H3 Ref2VA text encoderおよびVAE、StreamRender-H3 causal decoderが必要で、README記載の取得量は合計約216 GB。TAE proxy encoderは任意。

## 実行条件

- README記載の要件はLinux、Python 3.11または3.12、NVIDIA CUDA、単一ノード上の96 GiB以上のGPU 8基。環境ガイドに従って環境を用意し、リポジトリルートから`invoker_render.py check-env`で確認する。READMEにはstandalone lockfileはないとある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの環境ガイドに従ってLinux・Python・CUDA環境を用意する。2. Hugging FaceからInvoker-Render、MiniMax-H3、StreamRender-H3の必要ファイルを取得する。MiniMax-H3およびStreamRender-H3の配布ページでCommunity Licenseへの同意が必要。3. `invoker_render.py prepare`でダウンロードを検査し、重みへの参照を含む設定bundleを作成する。4. `invoker_render.py check-env`で環境を確認する。詳細なデプロイ手順はREADMEの`docs/INFERENCE.md`を参照。

## 変更履歴

- 2026-12-24: 初回登録

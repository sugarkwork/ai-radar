---
name: "ComfyUI-Steppe"
genre: "video-gen"
url: "https://github.com/tensorforger/ComfyUI-Steppe"
repo: "tensorforger/ComfyUI-Steppe"
license: "MIT"
stars: 214
language: "Python"
created: "2026-11-21"
updated: "2026-12-08"
forks: 17
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 203
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/dextune/status/2129946535177707792"]
fetched_at: "2026-12-09T16:36:33.428969+00:00"
---

# ComfyUI-Steppe

## 出来ること

- VAEの潜在表現に対して専用の生成型アップスケーラーを適用し、2倍の解像度化を行う。Wan 2.1 VAE系では画像・動画、FLUX.2 VAE系では画像、MiniMax-H3動画VAEでは解像度とフレームレートの2倍化に対応するとREADMEに記載されている。動画では潜在フレーム補間による2倍フレームレート化も可能。README記載の性能・品質やベンチマークは作者による報告であり、独立した検証結果ではない。

## 目的・背景

- ベースモデルの追加サンプリングやhires fix、プロンプトを使わず、アップスケール後の潜在表現をVAEで直接デコードする設計。画像の細部生成をアップスケーラー側で行うことを目的としている（公式READMEの説明）。

## 依存関係

- READMEの手動導入手順ではComfyUIとrequirements.txtの依存関係を使用する。ノードは初回利用時に選択したモデル重みをダウンロードする。モデルは入力潜在表現に対応するVAE系を選ぶ必要がある。

## 実行条件

- ComfyUIのカスタムノードとして導入できる。モデル重みは初回利用時にComfyUI/models/latent_upscale_modelsへダウンロードされる。対応モデルはREADME記載のWan 2.1系、FLUX.2系、MiniMax-H3動画系。GPU、VRAM等の一般的な最低要件は、提示されたREADME範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手動導入: ComfyUI/custom_nodesへ移動し、`git clone https://github.com/TensorForger/ComfyUI-Steppe`を実行後、`pip install -r ComfyUI-Steppe/requirements.txt`を実行する。ComfyUI-Managerで「Steppe」を検索して導入する方法と、`comfy node install steppe`によるComfy CLI導入方法も記載されている。H3動画の場合はLoad Steppe UpscalerでH3用重みを選び、H3動画VAEの24チャンネル潜在表現をSteppe Upscale Latentに接続し、同じVAEでデコードする。

## 変更履歴

- 2026-12-09: 初回登録

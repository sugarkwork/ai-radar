---
name: "ComfyUIノード LTX Fast DiffVAE の導入・設定と検証情報"
genre: "video-gen"
url: "https://vfx-desk.com/articles/comfyui-ltx-fast-diffvae"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "作者の速度約2倍、VRAMピーク最大約40%減、出力99.98%一致という数値はREADMEの報告。GPU・解像度・フレーム数や一致率の算出方法は確認できず、他環境で同じ結果が得られるかは不明。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135255626758676821"]
fetched_at: "2026-12-23T22:30:38.770954+00:00"
---

# ComfyUIノード LTX Fast DiffVAE の導入・設定と検証情報

## テーマ

- LTX-2.5 の拡散動画VAEを対象とするComfyUIカスタムノードの紹介記事。VAE loaderとVAE Decodeの間にLTX Fast DiffVAEを接続する。VAE Decode (Tiled)にも接続できる。畳み込み版VAEは高速化対象外。

## 著者の主張

- 記事は作者WhatDreamsCostのREADMEに基づき、約2倍のデコード速度、最大約40%のピークVRAM削減、テスト出力の99.98%一致を紹介している。作者は余裕が生じた場合にtile_sizeを512から1024へ上げる例や、通常のVAE Decodeを試す方法を挙げる。

## 裏取り・注意点

- READMEで接続手順と対象モデルを確認。ComfyUI ManagerでLTX Fast DiffVAEを検索するか、リポジトリをComfyUI/custom_nodes/にcloneし、pip install -r requirements.txtを実行する手順がある。READMEはRTX 30シリーズ以降のNVIDIA GPUを要求。pyproject.tomlはPython 3.10以上、requirements.txtはWindowsでtriton-windows 3.0.0以上、Linuxでtriton 3.0.0以上を指定。LICENSEはGPLv3。Tritonのimportに失敗した場合の対処として、READMEはComfyUIのPython環境でのインストールと再起動を案内する。効果の実用性・再現性は未確認。LTX-2.5本体の利用条件は別途確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESK記事 https://vfx-desk.com/articles/comfyui-ltx-fast-diffvae
作者README https://github.com/WhatDreamsCost/ComfyUI-LTX-Fast-DiffVAE/blob/main/README.md
依存関係・実行条件 https://github.com/WhatDreamsCost/ComfyUI-LTX-Fast-DiffVAE/blob/main/pyproject.toml
https://github.com/WhatDreamsCost/ComfyUI-LTX-Fast-DiffVAE/blob/main/requirements.txt
ライセンス https://github.com/WhatDreamsCost/ComfyUI-LTX-Fast-DiffVAE/blob/main/LICENSE

## 変更履歴

- 2026-12-23: 初回登録

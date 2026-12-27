---
name: "Steppe-AyVAE-2D"
genre: "image-gen"
url: "https://huggingface.co/TensorForger/Steppe-AyVAE-2D"
model: "TensorForger/Steppe-AyVAE-2D"
license: "mit"
downloads: 1626
likes: 5
created: "2026-12-21"
updated: "2026-12-26"
flags: ["unverified"]
risk_notes: "モデルカード本文はこの確認環境で直接取得できず、パラメータ数やモデル固有の実行条件は確認できていない。投稿にある「最大約1GB」の根拠も確認できず。透明画像・ComfyUI対応・反復拡大の手順は公式のComfyUI-Steppe READMEに記載があるが、対象モデルの実機動作は独立検証していない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/sep_is_heim/status/2137024671279169860"]
fetched_at: "2026-12-27T06:18:41Z"
---

# Steppe-AyVAE-2D

## 出来ること

- 画像をVAE潜在表現上で拡大するSteppeのAyVAE-2D向けモデル。公式READMEでは、画像ファイルをAyVAEでエンコードしてSteppe Upscale Latentに通し、AyVAEでデコードする手順を案内している。RGBAではエンコードとデコードのalpha設定を有効にし、入力のMASKを接続する。

## 目的・背景

- 画像生成モデルの潜在表現を拡大し、VAEで画像に戻すワークフローを提供する。公式READMEは、同じノードでrepeatsを設定して複数回拡大できると説明している。

## 収録ファイル

- 公式READMEは、AyVAEファイルを`vae/`、拡大モデルを`latent_upscale_models/`に配置する構成を案内している。対象モデルカードのファイル一覧とパラメータ数は取得できず、個別の収録ファイル名は確認できていない。

## 実行条件

- 公式READMEにあるComfyUI手順では、ComfyUI-ManagerでSteppeを検索して導入するか、`comfy node install steppe`を実行し、ComfyUIを再起動する。手動導入ではComfyUIのPython環境で依存関係をインストールする。公式READMEはコードとAyVAE-2D、Steppe-AyVAE-2DのライセンスをMITと記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 画像入力は`Load Image → AyVAE Encode → Steppe Upscale Latent → AyVAE Decode → Save Image`の順で接続する。RGBAを保持する場合はエンコード・デコード両方でalphaを有効化し、MASKも接続する。潜在表現から使う場合は、必要に応じてSteppe Translate LatentでAyVAE形式に変換してから拡大し、AyVAE Decodeで画像化する。repeatsは1回で2倍、2回で4倍とREADMEに記載されている。

## 変更履歴

- 2026-12-27: 初回登録

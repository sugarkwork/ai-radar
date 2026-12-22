---
name: "AmaFloat版 FLUX.2-klein-4B"
genre: "image-gen"
url: "https://huggingface.co/AmaLS367/FLUX.2-klein-4B-AmaFloat"
model: "AmaLS367/FLUX.2-klein-4B-AmaFloat"
license: "apache-2.0"
downloads: 0
likes: 1
created: "2026-12-20"
updated: "2026-12-21"
flags: ["unverified"]
risk_notes: "FLUX.2-klein-4Bの7.22→5.32 GiB、速度差、出力一致は投稿者が報告したColab Tesla T4での結果であり、独立検証は未確認。指定モデルカード本文を取得できず、カード内のファイル構成・実行条件・ライセンス表示は確認できなかった。AmaFloat公式READMEのdiffusers/ComfyUI対応説明はSANAおよびWan2.1の例で、FLUX.2-klein-4B固有の互換性や手順を裏付けるものではない。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/sep_is_heim/status/2135149614257095084"]
fetched_at: "2026-12-22T07:30:00Z"
---

# AmaFloat版 FLUX.2-klein-4B

## 出来ること

- 投稿者の評価記事では、FLUX.2 Klein 4Bの重みをAmaFloatで圧縮し、推論中に展開する構成を紹介している。著者報告のColab Tesla T4測定ではモデル常駐VRAMが7.22 GiBから5.32 GiBになり、512²のforward passは585 msから681 ms、1024²では2361 msから2492 ms。出力テンソルはビットレベルで一致したと投稿者は述べている。これらは記事中の報告値で、独立実測ではない。

## 目的・背景

- 量子化による精度変更を避けながら、重みを圧縮した状態でVRAMに保持する方法を示す投稿者の記事。AmaFloat公式READMEはdiffusersのPyTorchモデルに対し `import amafloat`、`amafloat.compress(pipe.transformer)` とする手順を掲載している。READMEの実例はSANA 600MおよびWan2.1で、FLUX.2固有の対応を示すものではない。

## 収録ファイル

- 指定Hugging Faceモデルカード本文を取得できず、収録ファイルの一覧は確認できなかった。

## 実行条件

- 投稿者の記事ではFLUX.2 Klein 4BをGoogle ColabのTesla T4で測定したと記載。公式AmaFloat READMEにはdiffusers向け `amafloat-torch` の利用例があるが、このモデル固有の依存バージョン、GPU要件、必要VRAM、実行条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- AmaFloat公式READMEの一般手順は、diffusersのpipelineを用意した後に `import amafloat` を実行し、`amafloat.compress(pipe.transformer)` を呼び出すこと。`amafloat.set_budget(pipe.transformer)` は任意で、空きVRAMに応じて一部レイヤーをBF16常駐させると説明されている。この手順が指定FLUX.2モデルで動くかは未確認。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "Qwen4-35B-A3B LookAtMyQuant 3.5–10.6GB"
genre: "other"
url: "https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB"
model: "shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB"
license: "未確認"
flags: ["unverified"]
risk_notes: "投稿にあるRTX 3060での195.33 tok/s、通常デコード63–69 tok/s、16K Prefill約2325 tok/s、512Kコンテキストは、このモデルカードでは確認できない。モデルカードがこの版について記載する速度はH100 80GBで3.06 tok/s（LookAtMyQuant 0.6.2、stock router、64トークン生成、ウォームアップ後。モデル読み込みとプロンプト読み込みを除外）。投稿の測定条件・値と対象版の一致は未確認。ライセンス表記も確認できない。"
downloads: 152947
likes: 477
created: "2026-12-05"
updated: "2026-12-15"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2131990222460350502"]
fetched_at: "2026-12-27T04:09:48Z"
---

# Qwen4-35B-A3B LookAtMyQuant 3.5–10.6GB

## 出来ること

- Qwen4-35B-A3Bを分割量子化したテキスト生成モデル。モデルカードでは、常駐ウェイトとストレージから読み込むcold expertを分け、stock / fastのルーターモードを切り替える構成を説明している。カード記載の評価値・性能値は配布者の報告であり、独立検証ではない。

## 目的・背景

- モデルカードによると、3.5GBのピークRAMとストレージ上のcoldデータを使う分割チェックポイントとして作成され、8GBメモリの端末を想定している。モデル名の「10.6GB」はダウンロード全体のサイズではないとカードに明記されており、このリポジトリ全体は18.56GBと記載されている。

## 収録ファイル

- カード記載: packed層ウェイト、cold expertの.binファイルとメタデータ、packed head / embedding、PLE n-gram関連ファイル、steering.safetensors、luts.safetensors、manifest.json、config.json、tokenizer関連ファイルなど。

## 実行条件

- 作者のモデルカードではLookAtMyQuant runtimeがApple Silicon MLXとNVIDIA CUDAに対応すると説明。CUDA実行例では `--device cuda` を指定する。カードはこの版のピークRAMを3.5GB、coldデータを15.62GB、ディスク合計を18.56GBと記載している。実機での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載の手順: `pip install git+https://github.com/ShinMegamiBoson/lookatmyquant.git` でruntimeを導入し、`lamq generate shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB -p "質問" --stats` を実行。CUDAでは `--device cuda --router-mode stock` を追加する。fastモードは `--router-mode fast` で選択できる。

## 変更履歴

- 2026-12-27: 初回登録

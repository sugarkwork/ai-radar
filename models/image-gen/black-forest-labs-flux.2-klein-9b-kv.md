---
name: "FLUX.2 [klein] 9B-KV"
genre: "image-gen"
url: "https://huggingface.co/black-forest-labs/FLUX.2-klein-9b-kv"
model: "black-forest-labs/FLUX.2-klein-9b-kv"
license: "other"
flags: ["unverified"]
risk_notes: "速度比は公式リポジトリの掲載値であり、測定機器や測定方法の詳細は当該解説に記載されていない。モデル利用にはHugging Faceのアクセス条件への同意が必要。商用・本番用途には別途ライセンスが必要。"
downloads: 2928
likes: 245
created: "2026-03-09"
updated: "2026-11-19"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133382949915562140"]
fetched_at: "2026-12-25T08:16:14Z"
---

# FLUX.2 [klein] 9B-KV

## 出来ること

- 公式カードによると、テキストからの画像生成と参照画像を使った編集に対応する。初回のノイズ除去で参照画像のKey/Valueを保存し、後続ステップで再利用する。9Bのフローモデルに8BのQwen3テキスト埋め込みモデルを組み合わせ、4推論ステップに蒸留されている。出力文字の歪みや指示との不一致が起こり得る。出典 https://huggingface.co/black-forest-labs/FLUX.2-klein-9b-kv

## 目的・背景

- 参照画像を各ステップで再計算する負荷を減らす設計。公式解説では各参照画像が1024×1024の場合、出力1024×1024で1枚1.40倍、2枚1.77倍、3枚1.99倍、4枚2.22倍の速度比を掲載する。出力512×512では4枚で2.66倍、1440×1440では1.85倍。公式カードの「最大2.5倍」と解説表の条件別数値は一致しないため、比較には条件付きの表を参照する。独立実測値ではない。出典 https://github.com/black-forest-labs/flux2/blob/main/docs/flux2_klein_kv_cache.md

## 収録ファイル

- 公式配布ツリーにはflux-2-klein-9b-kv.safetensors（18.2 GB）、model_index.json、scheduler、text_encoder、tokenizer、transformer、vae、README.md、LICENSEがある。出典 https://huggingface.co/black-forest-labs/FLUX.2-klein-9b-kv/tree/main

## 実行条件

- 公式カードは約29GB VRAMとNVIDIA RTX 5090以上を目安として示す。Diffusersの例はPyTorch、CUDA、bfloat16を使用する。非商用ライセンスv2.1は非商用・非本番利用を許諾し、営利利用には別途許諾を求める。出力自体の商用利用にはライセンス上の例外・制限がある。出典 https://huggingface.co/black-forest-labs/FLUX.2-klein-9b-kv/blob/main/LICENSE

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEはDiffusersを導入・更新し、Flux2KleinKVPipeline.from_pretrainedに対象モデルIDとtorch.bfloat16を指定してCUDAへ移す例を示す。編集時はpipeにprompt、image、height、width、num_inference_steps=4を渡す。公式CLIではKLEIN_9B_KV_MODEL_PATHを設定し、scripts/cli.pyに--model_name flux.2-klein-9b-kvを指定する。参照画像はinput_imagesで指定する。出典 https://huggingface.co/black-forest-labs/FLUX.2-klein-9b-kv/blob/main/README.md と https://github.com/black-forest-labs/flux2/blob/main/docs/flux2_klein_kv_cache.md

## 変更履歴

- 2026-12-25: 初回登録

---
name: "Ostris Tokenizer DI16 v1"
genre: "image-gen"
url: "https://huggingface.co/ostris/ostris_tokenizer_di16_v1"
model: "ostris/ostris_tokenizer_di16_v1"
license: "apache-2.0"
downloads: 253
likes: 4
created: "2026-12-14"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "品質比較と速度・メモリに関する数値は配布者による記載で、独立検証は確認できていません。比較は単一画像であり、作者自身もベンチマークとして一般化できない旨を記載しています。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2133020543292981481"]
fetched_at: "2026-12-26T05:56:49.948892+00:00"
---

# Ostris Tokenizer DI16 v1

## 出来ること

- 画像を16×16ピクセル単位のトークン格子に符号化し、整数コード列から画像へ復元する離散画像トークナイザー。配布者の説明では1トークンあたり8個のコードを使い、各コードの語彙数は64,000。画像の縦横は16の倍数が必要。

## 目的・背景

- 自己回帰モデルやマスクトークンモデルが画像を扱えるよう、画像を整数コードの格子に変換する目的で公開されています。配布者は、1位置あたり複数コードを使う設計により同じ格子上で情報量を増やす一方、上位モデルが各位置で8コードを出力する必要があると説明しています。

## 収録ファイル

- 配布ページにはfp16重み ost​​ris_tokenizer_di16_v1.safetensors、Diffusers用の modeling_ostris_tokenizer.py、config.json、比較画像 assets/、LICENSEが記載されています。taef2の重みは重みファイルに含まれるとの説明です。

## 実行条件

- 配布者の利用例はPython、PyTorch、Diffusersを使用し、GPUではtorch_dtype=torch.float16を指定しています。CPUでは精度指定を省いてfp32で使うよう説明されています。ページ上の簡易例には diffusers、transformers、accelerate のインストールが示されています。GPUの具体的な型番・必要VRAMは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- DiffusersのAutoModel.from_pretrained("ostris/ostris_tokenizer_di16_v1", trust_remote_code=True, torch_dtype=torch.float16)で読み込み、GPUへ.to("cuda")。入力テンソルは[B, 3, H, W]、値域[-1, 1]、HとWは16の倍数とし、tokenizer.encode(x)でコードを取得、tokenizer.decode(indices)で復元します。配布者はremote codeの有効化を例示しています。

## 変更履歴

- 2026-12-26: 初回登録

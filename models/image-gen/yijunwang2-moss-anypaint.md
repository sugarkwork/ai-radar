---
name: "MOSS AnyPaint"
genre: "image-gen"
url: "https://huggingface.co/yijunwang2/moss-anypaint"
model: "yijunwang2/moss-anypaint"
license: "apache-2.0"
downloads: 3482
likes: 23
created: "2026-11-13"
updated: "2026-11-14"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/Machinedelusion/status/2121651120666021977"]
fetched_at: "2026-12-15T23:31:32Z"
---

# MOSS AnyPaint

## 出来ること

- モデルカードでは、MOSS-Image-Base向けの任意形状マスクによる画像内編集、キャンバス拡張、離れた複数領域や細い・曲がった領域の編集を説明している。白いマスク領域を生成・編集し、黒い領域を保持する仕様。カード記載の制限として、生成領域が大きい場合に無関係な内容が加わることがある、細いマスクの形状や小物の位置・数は変わりうる、未編集領域のRGB値もVAEデコードでわずかに変化しうる。これらはモデルカード上の説明であり、独立した実機評価ではない。

## 目的・背景

- モデルカードは、同一キャンバス内の編集とキャンバス外への拡張を、任意形状や複数領域のマスクで扱うアダプターとして紹介している。

## 収録ファイル

- モデルカードのファイル一覧にはmoss_anypaint_rank32.safetensors、example.py、pipeline.py、anypaint.py、requirements.txt、runtime_lock.json、LICENSE等が掲載されている。BaseモデルとBase 8-step DMD2アダプターは別途取得する。

## 実行条件

- モデルカード記載ではPython 3.11以降、BF16対応CUDA GPUが必要。PyTorchはCUDA環境に合うwheelを先に導入する。推奨設定はMOSS-Image-BaseとBase 8-step DMD2、8 steps、CFG 1、shift 5。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の手順: `pip install huggingface_hub`、`hf download yijunwang2/moss-anypaint --local-dir moss-anypaint`、`cd moss-anypaint`、`pip install -r requirements.txt`。続いて`python example.py --source input.webp --mask mask.png --output result.webp --width 1536 --height 1024 --bbox 0 0 1024 1024 --prompt "a bright modern studio, complete coherent composition"`を実行する。純粋なinpaintingでは`--bbox`を省略し、入力画像と出力キャンバスを同じサイズにする。これは配布者の提示する手順で、ここでは実行・再現確認していない。

## 変更履歴

- 2026-12-15: 初回登録

---
name: "MiniMax H3-Image GGUF"
genre: "image-gen"
url: "https://huggingface.co/Hearthscale/MiniMax-H3-Image-GGUF"
model: "Hearthscale/MiniMax-H3-Image-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "配布ページにある量子化別の品質評価と速度値は配布者の記載で、独立測定としては確認していない。元モデルのCommunity License Agreementには利用地域等の制限があると案内されているため、利用前に条件を確認する必要がある。"
downloads: 720273
likes: 32
created: "2026-11-10"
updated: "2026-11-10"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2123682843134169215"]
fetched_at: "2026-12-25T16:42:33+00:00"
---

# MiniMax H3-Image GGUF

## 出来ること

- 配布ページでは、MiniMax H3-Imageのpruned diffusion transformerをGGUFに量子化したファイルとして案内。元モデルはテキストからの画像生成と画像編集に対応し、最大16メガピクセル、蒸留時の6ステップ利用と説明されている。

## 目的・背景

- 配布者によると、Comfy-Org/MiniMax-H3-ImageのBF16重みをstable-diffusion.cppのconverterで変換し、stable-diffusion.cppおよびHearthscaleで使えるようにしたもの。

## 収録ファイル

- Q3_K_M（8.8 GB）、Q4_K_M（11.4 GB）、Q5_K_M（13.9 GB）、Q8_0（21.4 GB）のGGUFを掲載。各ファイルの品質説明は配布者による評価。

## 実行条件

- stable-diffusion.cppではMiniMax H3-Imageに対応するmaster-1088以降のビルドが必要。VAEはComfy-Org/MiniMax-H3-Imageから、テキストエンコーダーはleejet/MiniMax-H3-GGUFから別途用意する。VRAMが不足する場合はシステムメモリから重みをストリーミングする説明がある。Hearthscaleは0.3.2以降を案内。ライセンスは元モデルのMiniMax-H3-Image Community License Agreementに従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- stable-diffusion.cppでは配布ページの例に従い、`sd-cli`に`--diffusion-model`、`--vae`、`--llm`を指定し、`--cfg-scale 1 --sampling-method euler --sigmas minimax-h3-image`と画像サイズを渡す。画像編集では`-r`で参照画像を指定し、プロンプトに変更内容を書く。HearthscaleではServerのExploreからモデルを選ぶ手順が掲載されている。

## 変更履歴

- 2026-12-25: 初回登録

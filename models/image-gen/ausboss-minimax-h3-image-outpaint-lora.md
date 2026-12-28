---
name: "MiniMax H3 Image Outpaint LoRA"
genre: "image-gen"
url: "https://huggingface.co/ausboss/MiniMax-H3-Image-Outpaint-LoRA"
model: "ausboss/MiniMax-H3-Image-Outpaint-LoRA"
license: "other"
downloads: 12550
likes: 31
created: "2026-11-25"
updated: "2026-11-26"
flags: ["unverified"]
risk_notes: "大きな拡張、生成領域への文字・ロゴ追加、端で切れた顔の補完は作者未テスト。作者の作例・性能記述は独立検証ではない。商用利用前にMiniMax H3 Image Community License Agreementの条件確認が必要。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/wildmindai/status/2125538453911711967"]
fetched_at: "2026-12-28T19:46:24Z"
---

# MiniMax H3 Image Outpaint LoRA

## 出来ること

- MiniMax H3 Imageに適用し、画像の片側・複数側を拡張したり、回転した画像の角に生じた領域を補完したりするLoRA。作者は元画像の画素を最後に貼り戻すComfyUIワークフローも掲載している。画像を大きくしたり鮮明化したりする機能ではない。

## 目的・背景

- 作者の説明では、拡張領域を灰色で埋めた画像を入力し、元画像の構図を保ちながら外側を生成する目的で作成。学習にはUnsplashの写真206枚から作った412組を使用し、別の16枚をテスト用に保留したとのこと。これらは作者の報告で、独立した評価ではない。

## 収録ファイル

- LoRAファイル（約155 MB）とComfyUIワークフロー `workflows/minimax-h3-image-rotate-outpaint.json`。ワークフローは任意の2倍アップスケール工程を含むが、初期状態ではオフ。

## 実行条件

- ComfyUI 0.45以降、AusBoss nodes 2.21.2以降、MiniMax H3 Imageのモデル一式が必要。ワークフローにはINT8またはW4A8の拡散モデル、NVFP4/AWQのテキストエンコーダ、FP16 VAEの参照がある。作者は約4 MP、短辺2048 px以下を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 画像の拡張部分を単色 `#808080` でパディングし、ComfyUIでパディング済み画像を `image_1` としてMiniMax H3 Image Conditioningに渡す。LoRA強度1.0、BasicScheduler `simple` 6 steps、SamplerLCM、CFG 1の設定例が示されている。デコード後にAusBoss Stitch Inpaintで元画像を貼り戻す。作者は、実行前にComfyUIとAusBoss nodesを必要バージョン以上へ更新するよう記載。

## 変更履歴

- 2026-12-28: 初回登録

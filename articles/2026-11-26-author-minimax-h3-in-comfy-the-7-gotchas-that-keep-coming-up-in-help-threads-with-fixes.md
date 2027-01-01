---
name: "minimax H3 in comfy: the 7 gotchas that keep coming up in help threads (with fixes)"
genre: "article"
url: "https://www.reddit.com/r/comfyui/comments/1y5zcs2/minimax_h3_in_comfy_the_7_gotchas_that_keep/"
published: "2026-11-26"
flags: ["unverified"]
risk_notes: "解像度や設定による画質、速度、破綻の傾向など、記事中の一部は作者の解釈・推奨であり独立実測ではない。公式資料が裏付ける仕様と作者の見解を区別して読むこと。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/aiaicreate/status/2126207516719849887"]
fetched_at: "2027-01-01T05:23:43.347819+00:00"
---

# minimax H3 in comfy: the 7 gotchas that keep coming up in help threads (with fixes)

## テーマ

- ComfyUIでMiniMax H3を使う際に起きやすい問題と、設定・入力方法の対処例を7項目と補足で整理したチュートリアル記事。

## 著者の主張

- 作者は、参照画像サイズ、生成キャンバス、フレーム数、低解像度でのseed試行、入出力画像の縦横比、参照動画の接続、音声関連プロンプトの扱いを主な注意点として挙げる。たとえばReference to Videoノードの`ref_image_size`設定、参照動画のフレームバッチ接続、入力画像とノード解像度の比率合わせを提案している。品質や速度に関する推奨は作者の見解として扱う。

## 裏取り・注意点

- 作者は記事の根拠をモデルカード、ComfyUIドキュメント、ComfyUIの`nodes_minimax_h3.py`と説明し、自身のレンダリングを根拠にした記事ではないと明記している。MiniMax公式モデルカードは出力時間4〜15秒、24 FPS、短辺768pxを既定とする仕様を掲載し、ComfyUI公式ノードソースは参照画像の`match`/`max`設定と参照画像サイズ処理を記載している。これらは記事の仕様説明の一部を裏付けるが、画質改善などの効果や全推奨の再現性までは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事：[Reddit投稿](https://www.reddit.com/r/comfyui/comments/1y5zcs2/minimax_h3_in_comfy_the_7_gotchas_that_keep/)。照合資料：[MiniMax公式モデルカード](https://huggingface.co/MiniMaxAI/MiniMax-H3)、[ComfyUI公式ノードソース](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy_extras/nodes_minimax_h3.py)。

## 変更履歴

- 2027-01-01: 初回登録

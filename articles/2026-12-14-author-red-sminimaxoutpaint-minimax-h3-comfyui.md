---
name: "Red'sMiniMaxOutpaint：MiniMax H3で動画の枠を広げるComfyUIノード"
genre: "article"
url: "https://vfx-desk.com/articles/redsminimaxoutpaint"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "記事の記載では、ノードの導入と生成は未実施で、短いクリップでの品質も作者未確認。実用性・再現性は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/VFXDESK/status/2133729186988839329"]
fetched_at: "2026-12-24T21:29:05.122022+00:00"
---

# Red'sMiniMaxOutpaint：MiniMax H3で動画の枠を広げるComfyUIノード

## テーマ

- Red'sMiniMaxOutpaintは、ComfyUIで動画の周囲を広げ、追加領域をMiniMax H3で描き足すカスタムノード。キャンバス上で縁や角をドラッグして拡張範囲を決め、プロンプトで追加領域の内容を指示できる。参照画像は最大3枚まで接続できる。

## 著者の主張

- 記事がREADMEの説明として紹介する操作手順は、Load Videoで動画を読み込み、キャンバスの縁や角をドラッグするか上下左右の画素数を入力して拡張範囲を設定し、feather_pxとfeather_strengthで境界のなじませ方を調整、モデルとプロンプトを確認して実行するというもの。参照画像はref_image_1からref_image_3へ接続する。記事によると、ComfyUIはMiniMax H3対応版が必要で、Python環境にOpenCVも必要。README記載の制約として入力は24fps、キャンバス寸法は縦横32画素の倍数。

## 裏取り・注意点

- 記事本文に操作の流れ、依存条件、モデルファイル名、設定例、制約が掲載されているため、手順の出典は記事自体。記事はREADME・ライセンス等を読んだ一方、ノードの導入と生成は行っていないと明記し、短いクリップでの品質も作者未確認としている。したがって機能や仕様は記事およびREADMEの説明であり、独立した実機検証結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESK「ComfyUIノード Red'sMiniMaxOutpaint：動画の枠をキャンバス上でドラッグして広げ、外側を MiniMax H3 で描き足す」 https://vfx-desk.com/articles/redsminimaxoutpaint

## 変更履歴

- 2026-12-24: 初回登録

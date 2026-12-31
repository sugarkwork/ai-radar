---
name: "Comfy Tatamiで写真からPBRマップ5枚を作る手順"
genre: "article"
url: "https://vfx-desk.com/articles/yt-ytvecmo1kjo"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2138095227546263876"]
fetched_at: "2026-12-31T08:39:56.213805+00:00"
---

# Comfy Tatamiで写真からPBRマップ5枚を作る手順

## テーマ

- Comfy Tatamiを使い、地面などのテクスチャ写真からPBRマップ5枚を作る手順を紹介する記事。動画ではCinema 4D上で平面と球にマップを適用して確認する。

## 著者の主張

- 記事が紹介する動画の作者は、入力写真を2048×2048に整え、継ぎ目を処理してからComfyUIのテンプレートに読み込む方法を勧めている。継ぎ目処理にはPhotoshopの自作スクリプトを使い、未処理画像ではテンプレートのSeamless Tilingをfalseにするという。生成物はベースカラー、法線、ハイト、ラフネス、AOの5枚。記事によると、作者はCinema 4Dで平面と球に貼って見え方を確認している。

## 裏取り・注意点

- Comfy公式ドキュメントは5種類のPNG出力、正方形で真上から撮影した平坦かつ均等照明の入力、1024〜2048px程度が学習データに合うこと、継ぎ返し不要の画像ではtilingを無効にする設定を記載している。公式ブログはComfy Tatamiが金属度マップを予測しないこと、真上から見た平坦なテクスチャを想定し、2Kで最もよく動作すると説明する。公式ドキュメント上の必要条件はComfyUI 0.49.0以降。記事の手順と動画作者の説明をまとめたナレッジ記事であり、実用性や再現性は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日 2026-12-21）: https://vfx-desk.com/articles/yt-ytvecmo1kjo
Comfy公式ドキュメント: https://docs.comfy.org/tutorials/3d/comfy-tatami
Comfy公式ブログ: https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material
公式モデル配布ページ: https://huggingface.co/Comfy-Org/Comfy-Tatami

## 変更履歴

- 2026-12-31: 初回登録

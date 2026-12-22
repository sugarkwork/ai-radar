---
name: "H3GIF：絵コンテ1枚をループGIFにするComfyUIノード"
genre: "article"
url: "https://vfx-desk.com/articles/h3gif"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "記事の記述を確認したが、こちらでは導入・実行をしておらず、実用性と再現性は未確認。記事によれば、4K・64コマ入力のメモリ測定など一部の確認も未実施。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/VFXDESK/status/2122472389825163515"]
fetched_at: "2026-12-22T10:12:01.057691+00:00"
---

# H3GIF：絵コンテ1枚をループGIFにするComfyUIノード

## テーマ

- ComfyUI拡張 H3GIF を使い、格子状の絵コンテ画像をコマに分け、順序を設定してループGIFに書き出す手順を紹介する記事。

## 著者の主張

- 記事は、Storyboard Directorでコマ割りを指定するプロンプトを作り、画像生成モデルでコンタクトシートを生成した後、Grid Splitで分割し、AnimationやLoop Optimizerで再生順・つなぎ方を設定してGIF Exportで出力する流れを説明している。Python 3.10以降、Pillow 9.2以降、NumPy 1.23以降が必要とし、付属ワークフローにはH3-Image関連モデル3つが必要と記載。作者が掲載した計測記録として、ComfyUI v0.45.2・8GB RTX 4060 Laptop GPUで50通りを処理した結果も紹介している。これらは記事および作者側資料の記述である。

## 裏取り・注意点

- 記事は2026-11-13付。記事本文に具体的な導入・利用手順があるため、記事そのものを手順の出典として採用。公式リポジトリのREADMEも確認した。記事は本環境で実行しておらず、再現性・実用性は未確認。記事が紹介する計測値や効果は作者側の報告で、独立検証ではない。記事によれば、実行中のComfyUI画面でのワークフロー読込、主要ブラウザでのGIF表示、4K・64コマ入力のメモリ測定は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://vfx-desk.com/articles/h3gif
公式リポジトリ README: https://github.com/Hejunlong27/H3GIF

## 変更履歴

- 2026-12-22: 初回登録

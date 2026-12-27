---
name: "DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer"
genre: "image-gen"
url: "https://arxiv.org/abs/2612.12225"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "記載の処理時間は論文著者による端末上の測定で、独立検証ではない。論文の測定範囲ではモデル読み込み・コンパイル・ウォームアップ・ファイル書き込みを含まない。配布ページではコードとモデルは未公開とされている。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131282842554384771"]
fetched_at: "2026-12-27T19:50:14.246535+00:00"
---

# DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer

## テーマ

- DreamLite2は、テキストからの画像生成と、指示に基づく単一画像・複数画像編集をモバイル端末上で行うことを目指す0.39BパラメータのDiffusion Transformer。論文はモデル構成、学習と蒸留、4ステップ推論、iOS・Androidでの評価を説明する。

## 著者の主張

- 著者らは、線形attentionとfull attentionを組み合わせたDiT、VAE潜在表現の追加ダウンサンプリング、生成・編集エキスパートの学習と統合、2段階のstep distillationを提示している。論文の端末測定では1024×1024生成がiPhone 17 Proで1.926秒、Xiaomi 15 Proで2.069秒。編集は参照1枚でそれぞれ2.782秒・6.866秒、参照4枚で5.333秒・44.975秒。著者は、長い文章や複数領域・装飾書体を含む画像内文字の正確な描画を制限として挙げている。投稿者の「プロップのバリエーションを試す」という案は利用アイデアであり、論文中の実証結果ではない。

## 裏取り・注意点

- 論文本文にモデル構成・学習および推論手順と測定表があり、記事自体を手順・技術情報の一次資料として扱える。測定は著者らの報告であり独立実測ではない。論文の測定範囲はプロンプト処理からメモリ上のPNGエンコードまでで、モデル読み込み、コンパイル、ウォームアップ、ファイル書き込みは除外。著者プロジェクトページはコード・モデルを未公開と表示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv HTML v3）: https://arxiv.org/html/2612.12225v3
著者プロジェクトページ: https://echrao.github.io/DreamLite2/

## 変更履歴

- 2026-12-27: 初回登録

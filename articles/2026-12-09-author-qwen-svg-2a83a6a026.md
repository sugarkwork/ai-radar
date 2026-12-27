---
name: "Qwen-SVG：コードで視覚・言語・音声を統一して生成する"
genre: "article"
url: "https://qwen.ai/blog?id=qwen-svg"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "モデルの重み、モデル規模、利用ライセンス、生成処理を実行する手順は、確認した記事と公式リポジトリのREADMEから確認できない。記事中の例は著者による提示で、実用性や再現性を独立に検証したものではない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/masahirochaen/status/2131509853684478298"]
fetched_at: "2026-12-27T15:38:41.234043+00:00"
---

# Qwen-SVG：コードで視覚・言語・音声を統一して生成する

## テーマ

- Qwen-SVGが、画像・動画・文字・音声をコードとして表し、SVGを共通の出力形式にする構想を紹介する公式技術記事。

## 著者の主張

- 記事では、画像を`<path>`や`<linearGradient>`で記述し、`<animateTransform>`で動きを表現すると説明している。文字は`<text>`による組版や`<path>`による字形表現、音声は量子化した余弦係数などをコードに格納し、JavaScriptデコーダーで再構成する。著者は、画像・動き・字幕・音声をひとつのSVGにまとめる例を示し、音声例では107行のコードから73,168サンプルを再構成したと述べている。

## 裏取り・注意点

- 記事本文と公開日をQwen公式ブログで確認。公式GitHub READMEにも、`<cosine>`と`<band>`をJavaScriptデコーダーが使う説明、および単一SVGに複数要素をまとめる例がある。73,168サンプル等の数値は記事・作者側の提示であり、独立実測ではない。確認した公式リポジトリには技術報告書とREADMEが掲載されているが、利用可能なモデル重みや生成コード、ライセンスは確認できず、生成パイプラインの再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Qwen公式ブログ「Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation」 https://qwen.ai/blog?id=qwen-svg
公式リポジトリ README https://github.com/QwenLM/Qwen-SVG

## 変更履歴

- 2026-12-27: 初回登録

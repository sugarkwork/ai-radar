---
name: "Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation"
genre: "article"
url: "https://qwen.ai/blog?id=qwen-svg&show-html=home"
published: "2026-12-09"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2131630127414976777"]
fetched_at: "2026-12-27T13:14:27.277532+00:00"
---

# Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation

## テーマ

- Qwen-SVGが、画像・動画・テキスト・音声をコードで表す研究アプローチを紹介する公式技術記事。

## 著者の主張

- Qwenは、形状や色をSVGのpath・gradient・groupで記述し、animateTransformやCSS keyframesで動きを指定できると説明している。記事の茶の場面では、キャラクターの画像、動き、字幕、音声を1つのSVGに収め、ブラウザーで描画しJavaScriptで音声を復元する例を示す。CodeAudioは窓ごとの量子化cosine係数、gain、低レベルノイズのband情報を使うと説明。北京語音声の例では16 kHz、64 ms窓、32 ms hopを記載し、107行のコードで73,168サンプルを復元したと報告している。記事によれば、SVG内のテキストや描画要素、音声パラメーターはそれぞれ編集可能。これらは記事中の説明・例であり、独立した実測や一般的な再現性を確認した結果ではない。

## 裏取り・注意点

- Qwen公式記事の記載を確認。記事は技術レポートとSVG例への導線を示し、音声の窓処理、重なり部分の合成、gain指定の例を説明している。ここでは個別SVGの再生や編集を実機検証していないため、記事の説明と作者側の報告として扱う。Qwen自身もSVGの表現力には限界があると記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Qwen公式記事「Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation」。記事公開日 2026-12-09。

## 変更履歴

- 2026-12-27: 初回登録

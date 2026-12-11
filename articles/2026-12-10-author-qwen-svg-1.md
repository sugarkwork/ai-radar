---
name: "「Qwen-SVG」発表。画像・動画・文字に音声まで、1つのコードで生成"
genre: "article"
url: "https://pc.watch.impress.co.jp/docs/news/2163822.html"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "モデル重みは記事執筆時点で未公開と記事に記載。記事の機能説明はQwenの説明に基づき、独立した動作確認ではない。"
type: "article"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/pc_watch/status/2130983132019228966"]
fetched_at: "2026-12-11T05:42:28.033518+00:00"
---

# 「Qwen-SVG」発表。画像・動画・文字に音声まで、1つのコードで生成

## テーマ

- Qwen-SVGが画像・動画・文章・音声をコードで表現し、単一のSVGファイルにまとめる方式を紹介する記事。

## 著者の主張

- 記事は、Qwen-SVGがCodeImage、CodeVideo、CodeLanguage、CodeAudioを用いて静止画・動き・文字・音声をSVGに記述し、生成後もコードの一部を編集できると説明する。これは記事およびQwen側の説明であり、独立実測の結果ではない。

## 裏取り・注意点

- Qwen公式リポジトリのREADMEは、pathやlinearGradientによる描画、animateTransformまたはCSS keyframesによる動き、textやpathによる多言語文字表現、cosine係数等からJavaScriptで音声を復元する仕組みを説明している。READMEにはSVGをブラウザで開く例があるが、モデル重みの配布やモデルの実行手順は確認できない。記事は重みが執筆時点で未公開とする。READMEの例や機能説明は作者側の提示であり、独立検証ではない。

対応言語: READMEはCodeLanguageがmultilingual typesettingをサポートすると説明するが、対応言語の一覧や各言語での条件は確認できない。（出典: https://github.com/QwenLM/Qwen-SVG）
日本語対応: 不明（確認資料に明記なし）。

## 出典

- PC Watch記事（2026-12-10公開）と、記事がリンクするQwen-SVG公式READMEを参照。

## 変更履歴

- 2026-12-11: 初回登録

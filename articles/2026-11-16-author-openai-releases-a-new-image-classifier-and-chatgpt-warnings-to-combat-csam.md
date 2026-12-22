---
name: "OpenAI releases a new image classifier and ChatGPT warnings to combat CSAM"
genre: "article"
url: "https://techcrunch.com/2026/11/16/openai-releases-a-new-image-classifier-and-chatgpt-warnings-to-combat-csam/"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "記事中の「同じ数の虐待画像を検出しながらフラグを48%減らした」という数値はOpenAIの初期テストについての記事の記述であり、独立した評価結果ではない。分類スコアだけでCSAMや法的該当性を確定できず、スコアの解釈、閾値、誤検出・見逃しには運用上の評価と人手確認が必要。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/uehaj/status/2122470466103472504"]
fetched_at: "2026-12-22T10:04:15.887519+00:00"
---

# OpenAI releases a new image classifier and ChatGPT warnings to combat CSAM

## テーマ

- OpenAIが発表した児童性的虐待素材（CSAM）対策をTechCrunchが報じた記事。画像分類器、ChatGPTの警告・一時停止措置、開発者向け案内、捜査機関向けツールを扱う。

## 著者の主張

- 記事は、OpenAIがNCMECの協力を得て新しい画像分類器を開発し、選定された企業にAPI経由で無償提供すると報じている。記事によれば、OpenAIのパートナーとの初期テストでは、同数の虐待画像を検出しつつフラグ対象画像を48%減らした。また、ChatGPTでは該当するプロンプトに警告を表示し、アカウントを24時間停止する措置を加え、違反の繰り返しで永久停止となる可能性があるとしている。これらの数値・措置は記事がOpenAIの説明として報じた内容で、独立実測として確認したものではない。

## 裏取り・注意点

- OpenAIの公式モデルカードは、分類器が新規またはAI生成の可能性がある画像についてリスクスコアを返し、人手レビューの優先付けに使える一方、スコアだけで画像がCSAMであることや法的該当性を確定できないと説明している。公式APIガイドでは承認された組織向けの機能で、入力は画像、出力は分類シグナルであり、閾値は用途に応じて設定し、組織内のレビュー・報告手順に従うとしている。記事の初期テストの48%という結果は公式一次資料上で独立評価として確認できず、一般的な性能保証とは扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://techcrunch.com/2026/11/16/openai-releases-a-new-image-classifier-and-chatgpt-warnings-to-combat-csam/
OpenAI公式モデルカード: https://deploymentsafety.openai.com/csam-image-classifier/introduction
OpenAI公式APIガイド: https://developers.openai.com/api/docs/guides/csam-classifier

## 変更履歴

- 2026-12-22: 初回登録

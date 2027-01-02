---
name: "myFineNER: A Fine-Grained Burmese NER Benchmark with Transformer Models and Multilingual LLM Evaluation"
genre: "article"
url: "https://arxiv.org/abs/2612.39351"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "論文の評価結果は著者らの報告であり、ここでは独立再現していない。データセットの範囲はフォーマルなニュース文と口語文で、他領域や方言への一般化は論文の対象外。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/HEI/status/2137278813344031163"]
fetched_at: "2027-01-02T00:00:12.323023+00:00"
---

# myFineNER: A Fine-Grained Burmese NER Benchmark with Transformer Models and Multilingual LLM Evaluation

## テーマ

- ビルマ語の固有表現認識（NER）と品詞（POS）を併記したベンチマークmyFineNERを提示し、伝統的な系列ラベリング手法、多言語Transformer、プロンプトベースの多言語LLMを評価する研究。

## 著者の主張

- 著者らは、フォーマルなニュース文と口語文を含む4,918文、18種類の固有表現カテゴリからなるコーパスを作成したと報告。評価では微調整したTransformerが最良で、XLM-R Largeのmicro-F1は0.8319、macro-F1は0.7492と記載している。Gemini-2.5-Flashは評価対象のLLM中で最良だったが、最良の微調整モデルを下回ったとしている。

## 裏取り・注意点

- 論文の要旨と提出日をarXivの掲載ページで確認。コーパス規模・モデル比較・スコアは著者らが論文で報告した内容であり、独立した追試結果ではない。対象はフォーマルなニュース文と口語文で、他の文書領域や全方言を網羅するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.39351

## 変更履歴

- 2027-01-02: 初回登録

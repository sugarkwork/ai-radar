---
name: "WeVisDoc: From Coverage to Capability for Robust End-to-End Document Parsing"
genre: "article"
url: "https://arxiv.org/abs/2609.20423"
published: "2026-09-17"
flags: ["unverified"]
risk_notes: "ベンチマーク値や性能比較は論文著者の報告であり、独立した再測定ではない。実際の利用環境での再現性・効果は未確認。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2130971204907634828"]
fetched_at: "2026-12-28T02:25:07.524995+00:00"
---

# WeVisDoc: From Coverage to Capability for Robust End-to-End Document Parsing

## テーマ

- WeVisDocによる、文書ページ画像から構造化コンテンツを生成するエンドツーエンド解析手法。

## 著者の主張

- 著者らは、データ範囲を広げる段階と、残差エラーの診断を使ってデータ構築・配分を調整する段階からなる手法を説明している。2B・4Bモデルを報告し、4BはOmniDocBench v1.6で95.38、PureDocBenchの3トラック平均で75.54を達成したとしている。

## 裏取り・注意点

- 論文本文とTencent WeVisDoc公式READMEを確認。READMEにはページ画像からMarkdown、LaTeX形式の数式、HTML表を出力する説明と、vLLMまたはTransformersを使う実行手順がある。Python 3.10以上が必要と記載され、vLLM経由ではvLLM 0.11.1以上が必要。ベンチマーク結果は著者らの報告で、独立検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2609.20423
公式README: https://github.com/Tencent/WeVisDoc

## 変更履歴

- 2026-12-28: 初回登録

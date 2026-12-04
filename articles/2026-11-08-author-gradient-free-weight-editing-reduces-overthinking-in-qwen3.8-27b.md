---
name: "Gradient-Free Weight Editing Reduces Overthinking in Qwen3.8-27B"
genre: "article"
url: "https://concept.country/research/weight-space-programming.pdf"
published: "2026-11-08"
flags: []
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2120414479074673075"]
fetched_at: "2026-12-01T21:17:55.707856+00:00"
---

# Gradient-Free Weight Editing Reduces Overthinking in Qwen3.8-27B

## テーマ

- Qwen3.8-27Bの重み空間編集によって、推論時の思考トークン数とベンチマーク成績がどう変わるかを扱うConcept Countryのワーキングペーパー。

## 著者の主張

- 著者らは、順伝播で得た残差活性から方向を求め、交互に選んだ9層のdown-projectionへランク1の加算項として適用したと説明する。著者らの報告では、GPQA Diamondで思考トークン数を30.0%減らしつつ4.3ポイント、LiveCodeBench v6で29.2%減らしつつ13.0ポイント改善した。これらは論文中の実験結果の報告であり、独立した追試結果ではない。

## 裏取り・注意点

- 論文ページには、ベースモデルに加えて同じ規模のランダム編集を対照にした結果や、確認用ベンチマーク、成果物の公開について記載がある。著者らはIFBenchでの対照条件については境界的として主張を限定している。掲載した数値は著者らの報告として読む必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [論文PDF](https://concept.country/research/weight-space-programming.pdf) · [出版社の論文ページ](https://concept.country/research/weight-space-programming)

## 変更履歴

- 2026-12-04: 初回登録

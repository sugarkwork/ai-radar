---
name: "仕様書インスペクションの Agent 試作と評価の仕組み"
genre: "article"
url: "https://engineering.dena.com/blog/2026/10/intern-2026-daaq-agent/"
published: "2026-10-23"
flags: ["unverified"]
risk_notes: "評価結果（例: フィードバックありで必要率100%、ノイズ率15.2%）は記事の著者による報告。PRD 5本を各3回実行した条件での結果であり、独立した再現・実測ではない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/DeNAxAI_NEWS/status/2114643697992409291"]
fetched_at: "2026-11-27T14:24:54.198554+00:00"
---

# 仕様書インスペクションの Agent 試作と評価の仕組み

## テーマ

- DeNAの内製AIテストツールDAAQを題材に、仕様書の不備を資料横断で指摘するAgentを試作し、その出力を評価する仕組みを解説する記事。

## 著者の主張

- 著者は、Claude Agent SDKとVertex AIを用い、Agentが資料を検索・読み込みながら指摘を作り、機械検査、LLM as a Judge、人手評価を組み合わせて評価したと報告している。記事の実験では、PRD 5本を各3回実行した条件で、評価結果をAgentへフィードバックすると必要率が88.6%から100%に、LLM as a Judgeによるノイズ率が21.4%から15.2%に変化した。資料横断の矛盾は10件中7件を少なくとも1回で検出したという。

## 裏取り・注意点

- 記事本文で確認できたのは、著者が記述した試作構成・評価手順・実験結果であり、数値は著者の報告として扱う。実験は限定されたPRDと実行回数に基づき、記事自身もAgent出力の揺れや網羅性評価の限界を述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- DeNA Engineering「仕様書インスペクションの Agent 試作と評価の仕組み」https://engineering.dena.com/blog/2026/10/intern-2026-daaq-agent/

## 変更履歴

- 2026-12-04: 初回登録

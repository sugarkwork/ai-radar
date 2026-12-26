---
name: "Benchmark Factory: Agentic Benchmark Creation via Dataset Curation and Label-Free Quality Anchors"
genre: "eval"
url: "https://academy.dair.ai/papers/benchmark-factory-agentic-benchmark-creation-via-dataset-curation-and-label-free-2611.18890"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "著者らは単一組織の5つの開発者コホートで評価したと報告。専門家レビューは30件の小規模サンプルで、未記述の要件を含むタスクなどの限界も本文に記載されている。記事の手順を他のコードベースで再現した独立確認はない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2123959614874026316"]
fetched_at: "2026-12-26T07:48:35.339516+00:00"
---

# Benchmark Factory: Agentic Benchmark Creation via Dataset Curation and Label-Free Quality Anchors

## テーマ

- 組織内のマージ済みコード変更を使い、コーディングエージェント用ベンチマークを作成・検査するメタエージェントのループ。

## 著者の主張

- 記事が紹介する論文では、メタエージェントがコード変更からタスク候補を選ぶ検索クエリと評価設定を作り、相対的な性能順が既知のモデルを実行する。能力順序、難易度帯、実行間のばらつきなどの品質アンカーに通らない候補は、主にタスク選定や提示方法、パイプラインを調整して修復し、修復回数の上限後は人に回す。採否を決めるグレーダーと期待するモデル順は固定する。著者らは5つの開発者コホートでベンチマークを構築し、未使用のモデル設定でも想定した順序が得られた例や、意図的に壊したベンチマークがアンカーに拒否された結果を報告している。

## 裏取り・注意点

- 記事本文に手順の概要と論文の評価結果が掲載されている。これは著者らの報告であり、独立した再現結果ではない。論文はアンカー通過を有効性の必要条件であって十分条件ではないとし、専門家レビューの標本が小さく、未記述の要件を含むタスクが残ったこと、評価対象が単一組織に限られることを限界として挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [DAIR.AI Academy の記事](https://academy.dair.ai/papers/benchmark-factory-agentic-benchmark-creation-via-dataset-curation-and-label-free-2611.18890)（公開日 2026-11-13）。[arXiv 論文](https://arxiv.org/abs/2611.18890)

## 変更履歴

- 2026-12-26: 初回登録

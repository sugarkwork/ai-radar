---
name: "WePM: Hierarchical Conflict Reconciliation for Unified MLLMs"
genre: "article"
url: "https://arxiv.org/abs/2611.27365"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "論文中の性能・メモリ比較と、投稿者が述べるM5 Macでのデモは著者側の報告であり、独立した実測ではない。GitHub READMEではApache 2.0はコードのライセンスとされ、重みの条件は各Hugging Faceモデルリポジトリを参照するよう記載されているため、投稿文の「weights and code」双方Apache 2.0という条件は確認できない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/TencentAI_News/status/2125152448218034505"]
fetched_at: "2026-12-28T00:54:06.346808+00:00"
---

# WePM: Hierarchical Conflict Reconciliation for Unified MLLMs

## テーマ

- WePMは、画像・テキストの埋め込み、文章生成、型付き判断を単一のvision-language backboneで扱う2B/4Bモデル群。論文は、視覚情報の粒度、異なる教師信号、タスク間の最適化差を共有モデル内で調整する設計を説明する。

## 著者の主張

- 論文は、Multi-Granularity Visual Budgeting（MGVB）で固定の視覚トークン予算をglobal・regional・fine-grainedな情報に割り当て、Unified Listwise Knowledge Distillation（ULKD）で別々に収集された表現・生成データへ教師モデルのsoft guidanceを加え、Stable and Efficient Multitask Optimization（SEMO）で損失重みとタスク露出スケジュールを調整すると説明している。著者らは共有表現・生成評価のJoint scoreを最強ベースラインの38.15から52.74へ改善したと報告し、WePM-4Bについて30件のembedding、39件のgeneration、7件のdecisionベンチマークで平均スコアを報告している。これらは論文内の評価報告であり、独立実測ではない。

## 裏取り・注意点

- 論文本文には手法と評価設定の説明があり、arXivページからTencent/WeChat AIのGitHubリポジトリとモデル配布先へのリンクも確認できる。公式READMEは2B/4B、Transformers・GGUF・Apple silicon向けMLXの推論経路と、Python 3.10–3.13などの実行条件を記載している。README上のApache License 2.0はリポジトリのコードに適用され、重みのライセンスは各モデルリポジトリで確認する扱い。M5 Macでのデモ実行や比較値は投稿・著者側の主張として扱い、独立した再現確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・公開日：[arXiv:2611.27365](https://arxiv.org/abs/2611.27365)（HTML本文 https://arxiv.org/html/2611.27365v2）。公式配布・README：[Tencent/WePocketModel](https://github.com/Tencent/WePocketModel)。

## 変更履歴

- 2026-12-28: 初回登録

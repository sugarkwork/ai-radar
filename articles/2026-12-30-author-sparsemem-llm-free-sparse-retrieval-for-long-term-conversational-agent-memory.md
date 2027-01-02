---
name: "SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory"
genre: "article"
url: "https://arxiv.org/abs/2612.47959"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "数値は著者らの論文内評価であり、独立した再現確認ではありません。LLMベース手法との構築時間比較は、API待ちを除く推定シリアルLLM時間を基準にした値です。論文は受理後にコードを公開予定と記載しており、確認時点で公開実装を確認できていません。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2139084997151662439"]
fetched_at: "2027-01-02T02:24:34.207512+00:00"
---

# SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory

## テーマ

- 長期会話を持つエージェント向けに、会話履歴から質問への根拠を予算内で取り出す記憶・検索方式SparseMemを提案する論文。

## 著者の主張

- 著者らは、各会話ターンを学習済み疎表現に変換し、語彙単位の共有から離れたターン間の関係を、隣接ターンとその順序から局所関係を得る方式を提示しています。検索時は意味検索の上位ターンから関連ターンへ伝播する連想検索、隣接ターンも含めた文脈照合、読取予算内での文脈整理を組み合わせます。著者らの評価では、LoCoMoとBEAM 100Kで根拠再現率が平均相対9.4%、回答品質が平均相対5.3%向上し、LongMemEvalでは比較手法と同程度と報告。LLMベース手法に対する記憶構築速度は150〜3,600倍としています。

## 裏取り・注意点

- 論文本文で確認できた評価はLoCoMo、LongMemEval、BEAMでの実験です。回答品質はLLM judgeによる採点で、根拠再現率と回答品質の評価条件は本文に記載されています。構築速度の150〜3,600倍は、SparseMemのパイプライン全体と比較対象のLLM呼び出しに要する推定シリアル時間との比較であり、API待ちを含む壁時計時間での比較ではありません。著者ら自身が、利用した疎エンコーダは一般テキスト検索向けで長期会話記憶向けに微調整されていないと限界を記載しています。実装の独立検証はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Zhizhuo Yin、Yuyang Wang、Pan Hui, “SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory,” arXiv:2612.47959v1. arXiv要旨・本文（手法、実験、制約）: https://arxiv.org/abs/2612.47959 ; https://arxiv.org/html/2612.47959v1

## 変更履歴

- 2027-01-02: 初回登録

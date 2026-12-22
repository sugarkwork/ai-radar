---
name: "QMMR: Quantum-Inspired Redundancy Control for Retrieval-Augmented Generation"
genre: "article"
url: "https://arxiv.org/abs/2612.28510"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "論文の実験結果は著者らの報告であり、独立に再現・検証したものではない。最大46.5%の意味的冗長性削減は、論文記載の要約実験における関連度のみのベースラインとの比較で、BERTScoreの低下も報告されている。一般のRAG環境で同じ効果が得られるかは未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/THEROARINGSIGGY/status/2134181947022647747"]
fetched_at: "2026-12-22T11:00:16.546461+00:00"
---

# QMMR: Quantum-Inspired Redundancy Control for Retrieval-Augmented Generation

## テーマ

- 検索拡張生成（RAG）の検索後再ランキングで、クエリとの関連性を保ちながら選択済みパッセージ間の意味的な重複を抑える手法。論文は古典的MMR、SWAPテストに基づくQMMR-pure、密度行列を使う古典計算向けQMMR-inspiredを比較する。

## 著者の主張

- 著者らは6種類の要約データセットを用いた実験で、冗長性を考慮する各戦略が関連度のみのベースラインより意味的冗長性を低減し、抽象型要約では最大46.5%、抽出型要約では最大35.9%低減したと報告している。同時にBERTScoreの中程度の低下も報告。QMMR-pureは抽出型のニュースデータセットで、古典的MMRは多くの抽象型設定で品質と冗長性のバランスが良かったという結果も著者らの報告である。

## 裏取り・注意点

- 論文記載の処理手順は、(1) BM25で関連文書を検索、(2) 文書中の文をパッセージとして抽出しBM25で候補を検索、(3) 再ランキングでK件を選択、(4) 抽出型なら連結し、抽象型なら選択パッセージをLLMの文脈として要約する、というもの。QMMR-inspiredでは選択済み集合を等重みの密度行列として逐次更新し、候補との重複を二次形式で評価する。実験ではall-mpnet-base-v2、bge-reranker-v2-m3、Llama-3.1-8B-Instructを使用し、QMMR系のPCA次元は32、MMRのλは0.6と記載されている。これらは論文に記載された実験構成であり、一般環境での実用性や再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび本文（v1、2026-12-17公開）。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data"
genre: "article"
url: "https://arxiv.org/abs/2612.28288v2"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "性能値は著者らによる20化合物の評価。補足資料は再構築用の仕様を示す一方、論文の評価に使ったスクリプトとの差異と制約も記載しているため、仕様どおりの再現性や実用性能は未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2136294149171343859"]
fetched_at: "2026-12-25T09:48:19.803643+00:00"
---

# Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data

## テーマ

- 実測の一次元¹H・¹³C NMRデータと分子式から分子の結合構造を推定する、化学ルール、候補ごとのNMR順方向シミュレーション、複数エージェントによる候補検討を組み合わせた方式。補足資料には、エージェント構成、化学的な判定ゲート、シミュレーションと順位付けの仕様、20化合物のベンチマーク、Antigravity Teamworkを使った再構築手順がある。

## 著者の主張

- 著者らは、外部Web・データベースへのアクセスなしで、難しい20化合物の実験NMRベンチマークにおいてTop-1完全一致19/20（95%）、Top-3 20/20（100%）を報告している。同じGemini 4 Argonの単体モデルは50%、複数エージェントからNMR検証器を外した条件は35%だったとする。評価の正解判定は立体化学を無視した結合構造レベル。これらは著者らの論文内評価値で、独立実測ではない。

## 裏取り・注意点

- 論文と同じarXiv版の補足資料・READMEを確認。補足資料には再構築用の依存関係、データ契約、4段階のTeamwork手順、検証項目が記載され、20件の実験NMRデータも付属する。一方、補足資料自身が再構築仕様と評価済みスクリプトの既知の差異を段階ごとに開示している。ベンチマークは20件で、単体モデルに難しい問題を含むよう設計されたと論文は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv:2612.28288v2）と同版の補足資料・README。

## 変更履歴

- 2026-12-25: 初回登録

---
name: "Rethinking in Spikes: Mitigating Hallucinations in MDLMs with Step-Aware Decoding"
genre: "article"
url: "https://arxiv.org/abs/2611.12901"
published: "2026-10-14"
flags: ["unverified"]
risk_notes: "評価値は著者らの実験報告であり、独立実測ではない。投稿にある個別数値や実装・環境の詳細は、今回確認したarXiv概要ページだけでは照合できていない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123076263371759735"]
fetched_at: "2026-12-24T06:07:00.162486+00:00"
---

# Rethinking in Spikes: Mitigating Hallucinations in MDLMs with Step-Aware Decoding

## テーマ

- マルチモーダル拡散言語モデル（MDLM）のデノイジング中に生じる局所的なエントロピー急増と、幻覚の抑制を扱う研究。

## 著者の主張

- 著者らは、マスク位置の不確実性が全体として低下する一方、一部のステップで局所的なエントロピー急増が起き、幻覚と関連すると報告している。提案手法 StepRefine は急増を検出したステップで確率重み付き埋め込みを用いて複数回 refinement し、予測分布の安定性を見て通常の離散デノイジングへ戻す。論文では複数のMDLMとマルチモーダルベンチマークで幻覚指標等の改善を報告している。これらは著者らの実験結果であり、独立検証済みの効果を意味しない。

## 裏取り・注意点

- arXivの論文ページでタイトル、著者、公開日、概要を確認。概要はStepRefineのエントロピー急増検出、確率重み付き埋め込み、反復 refinement、分布安定性による切り替えを説明している。投稿にある個別ベンチマーク数値、MITライセンスのリポジトリ、依存環境の記述は、今回開いた論文概要ページでは確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv 論文ページ](https://arxiv.org/abs/2611.12901)

## 変更履歴

- 2026-12-24: 初回登録

---
name: "Tracking Any Point with Agentic Visual Reasoning (AgenTAP)"
genre: "3d-motion"
url: "https://arxiv.org/abs/2611.34943"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "The performance figures and dataset outcomes are reported by the paper’s authors; independent replication is not established here. The paper describes a research system, and practical reproducibility is not verified."
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2126028217299730620"]
fetched_at: "2026-12-31T23:58:32.502942+00:00"
---

# Tracking Any Point with Agentic Visual Reasoning (AgenTAP)

## テーマ

- AgenTAPは、動画や画像間で同一の物理的な表面点を対応付け、位置と可視性を推定する研究手法。点が一時的に見えなくなった後の再同定と、長時間の一人称動画における軌跡の再接続も扱う。

## 著者の主張

- 著者らは、VLMが初期の位置・可視性を推定した後、自ら調べる領域や視覚ツールを選び、得た証拠で予測を検証・修正する手順を説明している。専門視覚モデルによる候補位置の提示は任意で、最終対応はVLMが判断する。論文ではTrackingBenchを用いた比較と、再出現点の軌跡をつなぐEgoTAP-4Dの構築、同データを加えたD4RT訓練での追跡性能改善を報告している。

## 裏取り・注意点

- 手順と性能値は論文に記載された著者らの報告。独立した再現や実機での動作は確認していない。性能値は論文中の評価条件に依存するため、他の条件での性能を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載論文「Tracking Any Point with Agentic Visual Reasoning」。概要では「Starting from its own estimate, the agent autonomously chooses what to inspect and uses the resulting evidence to verify point identity and refine its predictions.」と説明されている。

## 変更履歴

- 2027-01-01: 初回登録

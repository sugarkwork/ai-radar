---
name: "Trustworthy Recursive Self-Improvement with Statistical Guarantees"
genre: "article"
url: "https://arxiv.org/abs/2611.10787"
published: "2026-11-07"
flags: ["unverified"]
risk_notes: "論文の理論保証は明示された仮定の下でのもの。記載された実験結果の独立再現性や、Claude Code の20スキル一覧への直接適用は確認していない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/N01ennn/status/2122687063115899207"]
fetched_at: "2026-12-23T02:28:22.905193+00:00"
---

# Trustworthy Recursive Self-Improvement with Statistical Guarantees

## テーマ

- 再帰的自己改善を行うエージェントが、候補となる変更をいつ採択するかを、逐次的な統計検定で制御する TRUST（Trustworthy Recursive Updates with Statistical Testing）を提案する論文。

## 著者の主張

- 著者らは、HotpotQA、DROP、APPS と DeepSeek-V4-Flash、Qwen-3.8-Flash を用いた実験で、greedy gate に比べて採択された劣位更新の平均比率を45.59%から2.78%に下げ、統計ゲートのベースラインより高い最終スコアを得たと報告している。これは論文中の著者報告であり、独立実測として確認した結果ではない。

## 裏取り・注意点

- 論文の Algorithm 1 は、候補更新を提案し、履歴を使って残りの false evolution rate（FER）予算から検定水準を割り当て、検証標本ごとの e-value を逐次計算する。証拠が閾値に達した場合に候補を採択し、達しなければ現行版を維持する。検証標本の再利用に対する overlap correction も含む。保証は論文に明記された仮定に依存する。論文掲載の手順をナレッジとして紹介するもので、実用上の再現性や特定の Claude Code スキル一覧への適用は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Gao, Zihe; Qi, Zhengling; Cui, Yifan, “Trustworthy Recursive Self-Improvement with Statistical Guarantees,” arXiv:2611.10787v1. arXiv HTML 本文の Algorithm 1 および実験要約を参照。

## 変更履歴

- 2026-12-23: 初回登録

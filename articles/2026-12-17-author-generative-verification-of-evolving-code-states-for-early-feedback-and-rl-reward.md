---
name: "Generative Verification of Evolving Code States for Early Feedback and RL Rewards"
genre: "eval"
url: "https://arxiv.org/abs/2612.29253"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2133987911204806943"]
fetched_at: "2026-12-23T09:38:05.760405+00:00"
---

# Generative Verification of Evolving Code States for Early Feedback and RL Rewards

## テーマ

- CodeVerifierは、コードの状態から判定、理由、修正に関係する行範囲を生成する検証モデル。コード候補の選別や編集へのフィードバックに利用する研究。実用性・再現性は未確認。

## 著者の主張

- 著者は、実行結果と成功した修正を学習に利用したと説明する。論文の二値判定精度はCodeVerifier 9Bが87.67%、教師モデル397Bが85.37%。LiveCodeBenchの残存誤りでは9Bによる1回の判定が追加8テスト相当の検出性能を示したと報告している。

## 裏取り・注意点

- 論文の評価対象は1,435の保留コード状態。数値は著者の実験結果であり、独立実測ではない。追加8テスト相当という結果は特定の評価条件に限られる。投稿にある重みの公開条件とApache 2.0ライセンスは今回確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Zihan Maほか、arXiv:2612.29253 v1（2026-12-17）。https://arxiv.org/abs/2612.29253

## 変更履歴

- 2026-12-23: 初回登録

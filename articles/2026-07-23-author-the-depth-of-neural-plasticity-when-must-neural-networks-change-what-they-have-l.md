---
name: "The Depth of Neural Plasticity: When Must Neural Networks Change What They Have Learned?"
genre: "article"
url: "https://arxiv.org/abs/2607.22748"
published: "2026-07-23"
flags: ["unverified"]
risk_notes: "実験結果は論文著者による報告であり、ここでは独立した再現・実機検証を確認していない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/arnaudmercier/status/2138464894340977145"]
fetched_at: "2026-12-31T04:59:51.002957+00:00"
---

# The Depth of Neural Plasticity: When Must Neural Networks Change What They Have Learned?

## テーマ

- ニューラルネットワークが新しいタスクに適応するとき、既存の計算をどう使うかを変えることと、その計算自体を変えることを区別する。さらに、適応の始点と終点で計算が保たれていても、途中の経路では一時的な変更が必要になる場合を扱う。

## 著者の主張

- 著者は、変更の許容範囲を再利用（D0）、アクセス可能性（D1）、能力（D2）、構造（D3）の階層として定式化し、どの段階が必要かはネットワークと操作条件に依存すると述べる。論文中の構成例では、共有重みCNNの連続遷移に必要なカーネル変更の最小ピーク量を $[1/G-B]_+$ と導出し、$GB\geq1$ ならルーティング変更だけで足りる条件を示す。また制御された画像選択課題について、32初期状態中26でアクセス変更のみの解を構成したと報告する。

## 裏取り・注意点

- arXiv本文で階層の定義、課題設定、数理的条件と導出、実験設定および結果の記載を確認した。実験値は論文内の著者報告であり、独立した再現結果として扱っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Zhaowen Fan, “The Depth of Neural Plasticity: When Must Neural Networks Change What They Have Learned?”, arXiv:2607.22748v3。

## 変更履歴

- 2026-12-31: 初回登録

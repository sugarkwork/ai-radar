---
name: "Physics-informed neural networks for Gibbs energy minimization: From single-phase, fixed-feed to multiphase equilibrium"
genre: "article"
url: "https://arxiv.org/abs/2612.30632"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2134888952444133632"]
fetched_at: "2026-12-21T06:29:35.911232+00:00"
---

# Physics-informed neural networks for Gibbs energy minimization: From single-phase, fixed-feed to multiphase equilibrium

## テーマ

- Gibbs エネルギー最小化を直接学習する物理情報ニューラルネットワーク（GEM-PINNs）。温度・圧力・供給組成から平衡組成を求める。元素収支には拡張ラグランジュ法または零空間による反応進行度のパラメータ化を用い、相の出現・消失は相補性条件で扱う。

## 著者の主張

- 著者は4種類の化学系で同規模のデータ駆動型ネットワークと比較した。零空間方式では化学種の精度と相の識別が同等以上で、学習後の推論は48並列プロセスの Reaktoro に対して最大1,514倍高速だったと報告している。一方、学習の1エポック当たりの時間は最大15倍だった。

## 裏取り・注意点

- unverified。結果は著者による比較報告であり、独立した実測は未実施。速度倍率は報告された比較条件での最大値で、一般的な高速化を保証しない。実用性と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Leonardo Boledi、Jenna Poonoosamy。arXiv v1、2026年12月18日投稿。https://arxiv.org/abs/2612.30632

## 変更履歴

- 2026-12-21: 初回登録

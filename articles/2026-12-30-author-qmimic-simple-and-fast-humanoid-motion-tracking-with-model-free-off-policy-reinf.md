---
name: "QMimic: Simple and Fast Humanoid Motion Tracking with Model-Free Off-Policy Reinforcement Learning"
genre: "article"
url: "https://arxiv.org/abs/2612.49114"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "論文の結果はシミュレーション上の評価であり、実機 Unitree G1 への転移性能は未検証と著者らが記載。RTX 5090 1基・10分・129,514動作およびMimicNowとの比較は論文中の著者報告で、独立実測ではない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2138854729711255864"]
fetched_at: "2027-01-02T03:08:39.391698+00:00"
---

# QMimic: Simple and Fast Humanoid Motion Tracking with Model-Free Off-Policy Reinforcement Learning

## テーマ

- モデルフリーのオフポリシー強化学習で、単一の方策に大規模な人型ロボット動作ライブラリを追従させるQMimicを扱う論文。

## 著者の主張

- 著者らは、HE-FastSACを大規模化し、簡略化したモーションサンプラーと組み合わせることで、世界モデルやシミュレータ勾配を使わずに学習できると報告している。シミュレーション上のUnitree G1でBONES-SEEDの129,514動作をRTX 5090 1基で10分以内に追従し、MimicNowと同等の精度を得たとしている。

## 裏取り・注意点

- これらの数値と比較は論文に記載された著者らの評価結果。論文は結果がシミュレーションに限られ、実機への転移は未検証と明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Thomas Bi, Carmelo Sferrazza, Raffaello D’Andrea, “QMimic: Simple and Fast Humanoid Motion Tracking with Model-Free Off-Policy Reinforcement Learning,” arXiv:2612.49114v1.

## 変更履歴

- 2027-01-02: 初回登録

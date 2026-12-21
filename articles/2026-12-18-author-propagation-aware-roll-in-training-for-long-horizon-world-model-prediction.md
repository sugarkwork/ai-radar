---
name: "Propagation-Aware Roll-in Training for Long-Horizon World Model Prediction"
genre: "article"
url: "https://arxiv.org/abs/2612.30937"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は独立に未確認。50ステップ予測の改善について、著者報告の対応付き区間はゼロを含む。"
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/arnaudmercier/status/2134890952976134418"]
fetched_at: "2026-12-21T06:27:27.151450+00:00"
---

# Propagation-Aware Roll-in Training for Long-Horizon World Model Prediction

## テーマ

- 再帰予測で生じる誤差を、新たに生じる局所誤差と既存誤差の伝播に分け、Propagation-Aware Roll-in Training（PAT）を提案する。

## 著者の主張

- 著者らは、固定した参照モデルで複数の深さまで予測を生成し、その予測を学習入力に使い、元の物理軌道の時刻を合わせた未来を教師信号にする。論文の設定では深さを1、3、5、学習時の予測長を5とする。HalfCheetah の8組の実験で、伝播MSEは7シードで低下し、相対低下率の中央値は10.12%と報告している。推論には学習したモデルのみを使う設計。

## 裏取り・注意点

- arXiv v1 の方法節と要旨で手順と報告値を確認。著者報告の伝播MSE低下率の95%ブートストラップ区間は1.04～19.96%。50ステップNRMSEは平均25.73%低下と報告されるが、対応付き区間はゼロを含む。実用性・再現性は独立に未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv 論文ページ https://arxiv.org/abs/2612.30937 。手法・実験の原文 https://arxiv.org/html/2612.30937v1

## 変更履歴

- 2026-12-21: 初回登録

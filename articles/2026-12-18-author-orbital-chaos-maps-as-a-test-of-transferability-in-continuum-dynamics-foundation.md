---
name: "Orbital Chaos Maps as a Test of Transferability in Continuum-Dynamics Foundation Models"
genre: "article"
url: "https://arxiv.org/abs/2612.29861"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "論文の数値結果と解釈は著者らの報告であり、ここでは独立に再現・検証していない。著者ら自身も全バックボーン微調整を予備的・限定的とし、位相オフセット条件では未実施、時間予測の改善も設定依存と記している。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2135054769920061586"]
fetched_at: "2026-12-21T17:31:27.708343+00:00"
---

# Orbital Chaos Maps as a Test of Transferability in Continuum-Dynamics Foundation Models

## テーマ

- MEGNO指標から作成した太陽・木星系の軌道安定性マップを用い、偏微分方程式に基づく連続体力学データで事前学習された基盤モデルWalrusが、軌道力学という異なる問題へどの程度転移できるかを評価する論文。

## 著者の主張

- 著者らは、半長径と離心率の2次元グリッド上で各点を独立に軌道積分してMEGNOマップを作成し、軌道位相の変化（phase-offset）と積分時間の変化（temporal）についてWalrusの予測を評価したと報告する。報告された平均Pearson相関では、位相オフセットのゼロショット予測は0.166で構造を回復できず、凍結バックボーン微調整でも改善しなかった。一方、時間予測では粗い設定で0.821、高解像度のregular設定で0.696とし、全バックボーン微調整はregular設定で0.712だった。著者らは時間予測の改善を控えめで設定依存と位置づけている。これらは論文中の著者報告である。

## 裏取り・注意点

- 論文本文にはデータ範囲、グリッド解像度、入力フレーム数、評価条件、相関値と限界が記載されている。著者らは、MEGNOマップは軌道安定性の有限時間診断であり、直接の軌道予測や漸近的な力学分類ではないと説明する。全バックボーン微調整は予備的で小規模、位相オフセット条件では未実施であり、より難しい設定では改善が一貫しないとも記載。数値や結論の独立再現は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Di Wu, Nataša Todorović, Aaron J. Rosengren, “Orbital Chaos Maps as a Test of Transferability in Continuum-Dynamics Foundation Models,” arXiv:2612.29861, v1（2026-12-18）。[arXiv要旨・書誌情報](https://arxiv.org/abs/2612.29861)、[論文本文](https://arxiv.org/html/2612.29861)。

## 変更履歴

- 2026-12-22: 初回登録

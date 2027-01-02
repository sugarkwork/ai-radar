---
name: "The Weight of Intelligence: How Many Experts Does a Robot Need?"
genre: "article"
url: "https://arxiv.org/abs/2612.51082v1"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "論文はarXiv v1の著者報告であり、独立した再現・査読状況はここでは確認していない。検証対象はロボット操作であり、コーディング等の他用途への有効性は未確認。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2139011261857714405"]
fetched_at: "2027-01-02T02:24:56.318387+00:00"
---

# The Weight of Intelligence: How Many Experts Does a Robot Need?

## テーマ

- Mixture-of-Experts（MoE）モデルで、特定タスク中に使われる専門家を記録し、利用頻度の低い専門家を再学習なしで削除するタスク特化の圧縮手法。対象論文はロボット操作エージェントで評価している。

## 著者の主張

- 著者らはDeepSeek V4.1 Flash 1214で各層384個の専門家から上位128個を残し、重みのGPUメモリ容量を140GBから51GBに削減したと報告。RoboTwinの500エピソードで成功率は57.6%から56.0%。論文では、150エピソード中のprefill・thinking・answer各フェーズで専門家の選択頻度を計測し、フェーズごとに均等加重して層別ランキングを作り、下位を削除する。これらの数値と手順は著者らの論文内報告である。

## 裏取り・注意点

- arXiv本文の方法節と実験結果に手順・数値が掲載されている。約64%減は140GBから51GBへの重み容量の減少（約63.6%）と整合する。成功率は論文記載のシミュレーション評価で、独立実測ではない。論文は他モデルや実機での結果も報告するが、一般的なコーディング・業務用途への効果はこの研究で確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv原論文 v1: https://arxiv.org/abs/2612.51082v1

## 変更履歴

- 2027-01-02: 初回登録

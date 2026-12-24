---
name: "NextDuplex: A Three-Tier Benchmark for Real-World Chinese Contact-Center Voice Agents"
genre: "eval"
url: "https://arxiv.org/abs/2612.39541"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "ベンチマークの規模・結果・公開物は論文著者の記載に基づく。独立した再現・実用性の確認は未実施。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136142495293526169"]
fetched_at: "2026-12-24T18:16:50.699173+00:00"
---

# NextDuplex: A Three-Tier Benchmark for Real-World Chinese Contact-Center Voice Agents

## テーマ

- 中国語の電話窓口向け音声エージェントを、単体タスク・固定条件の音声再生・対話型サンドボックスの3段階で評価するベンチマーク。

## 著者の主張

- 論文では、P1で音声認識やターン制御など9タスク、P2で300件の固定コンテキスト音声プローブ、P3で120件の複数ターンエピソードを使い、レイテンシ・信頼性・全二重対話のトレードオフを評価すると説明している。P2は統一1.5秒の応答予算で比較し、P3では状態・安全性・ストリーム・音声の4ゲートを検証する。

## 裏取り・注意点

- arXiv掲載の論文本文で、各段階の試験規模、入力条件、評価指標とP2/P3のプロトコルを確認。対象は中国語（本文ではMandarinと記載）の電話窓口エージェント。数値結果や公開物の実際の利用可能性、他環境での再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文（arXiv HTML）：https://arxiv.org/html/2612.39541v1
論文概要・公開日：https://arxiv.org/abs/2612.39541

## 変更履歴

- 2026-12-24: 初回登録

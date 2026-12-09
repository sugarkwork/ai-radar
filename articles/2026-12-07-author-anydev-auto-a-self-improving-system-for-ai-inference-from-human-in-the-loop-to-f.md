---
name: "Anydev-Auto: A Self-Improving System for AI Inference, from Human-in-the-Loop to Fully Automatic"
genre: "article"
url: "https://arxiv.org/abs/2612.10445"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "速度向上や評価結果は論文著者の報告であり、独立に再現・検証していない。LingBot-VAとJetson AGX Thorでの測定条件は論文本文に依存する。"
type: "article"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/crazyMLguy/status/2130529390744510581"]
fetched_at: "2026-12-09T13:28:05.713636+00:00"
---

# Anydev-Auto: A Self-Improving System for AI Inference, from Human-in-the-Loop to Fully Automatic

## テーマ

- Physical AI向け推論基盤を、コーディングエージェント、Verified Harness、再帰的自己改善（RSI）ループで最適化するAnydev-Autoの論文。

## 著者の主張

- 著者らは、各最適化の実行中にエージェントがFlashRTの実行時変更を探索・測定し、Verifierが証拠確認や実験コンテキストの復元を担うと説明している。さらにRSIエージェントがVerifierのルールを改善し、オフラインの比較再生で改訂を試験して人間の承認に回すという。LingBot-VAとNVIDIA Jetson AGX Thorでは、BF16比で作業エージェント単独3.37倍、Verified Harness追加で4.86倍、RSIを含む全体で10.1倍（920.9 ms）と報告。固定ランタイムスナップショットでの比較では、RSIで進化したVerifierによるエンジンが初期Verifier比1.97倍と報告されている。これらは論文著者による報告値。

## 裏取り・注意点

- 論文は評価対象、構成要素、比較結果を説明する一次資料である。FlashRT公式READMEも小バッチ・低遅延向け推論エンジンと、NVIDIA・AMD・Ascend向けバックエンドを説明している。ただしFlashRTのREADMEはAnydev-Autoの手順や論文の数値を独立に検証する資料ではない。ここに記載した性能値の独立再現は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2612.10445
FlashRT公式README: https://github.com/flashrt-project/FlashRT

## 変更履歴

- 2026-12-09: 初回登録

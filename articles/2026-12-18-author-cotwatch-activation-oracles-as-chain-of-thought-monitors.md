---
name: "CoTWatch: Activation Oracles as Chain-of-Thought Monitors"
genre: "eval"
url: "https://arxiv.org/html/2612.30946v1"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "著者らの評価は監視対象モデルとしてQwen3-8Bを用いた研究であり、他モデルへの一般化や敵対的な運用環境での有効性は確認されていない。Jailbreakのラベルは拒否表現の有無に基づき、有害な応答かどうかを直接評価するものではない。実用時の再現性・運用適性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/itarutomy/status/2135201156066357551"]
fetched_at: "2026-12-22T03:47:19.587436+00:00"
---

# CoTWatch: Activation Oracles as Chain-of-Thought Monitors

## テーマ

- 推論途中のモデルの活性化を読むActivation Oracle（AO）が、Chain-of-Thought（CoT）監視に使えるかを評価した研究論文。著者らは、中間推論から7種類の振る舞いを予測するベンチマークCoTWatchと、監視用に訓練したMonitorAOを報告している。

## 著者の主張

- 著者らは、既存AOの内部表現には回答に現れない情報がある「readout gap」を報告し、監視タスクを含む288,000例でQwen3-8BのLoRA版MonitorAOを訓練した。論文の6タスク平均AUCはMonitorAOが分布内0.88、分布外0.79で、既存AOや同じ位置のテキストを読む訓練済み監視役を上回った一方、全文を読むTTM-fullは0.91、0.83で上回った。著者らの閾値移行実験では、順位性能が比較的保たれていても固定警報閾値の判定性能が崩れる例があり、16個のラベル付き対象クラスタで閾値を再調整すると回復する場合があった。これらは論文内の実験結果・著者らの解釈であり、独立実測ではない。

## 裏取り・注意点

- 論文本文で確認できるCoTWatchの7タスクはBacktracking、Verification、Answer Change、Forced Answer、Jailbreak、Prompt Leakage、Tool Call。多言語分割として中国語・ドイツ語・ペルシア語・スワヒリ語が記載されているが、日本語対応は確認できない。ラベルとMonitorAOの評価はQwen3-8Bを対象にしており、論文は新しい監視質問への一般化にも限界を報告している。Jailbreakラベルは拒否の有無に基づくため、有害性の判定とは区別が必要。論文の実験報告を超える実用効果や再現性は確認していない。

対応言語: CoTWatch論文が記載する多言語分割: 中国語、ドイツ語、ペルシア語、スワヒリ語。ベンチマーク分割の言語であり、MonitorAOの一般的な対応言語を意味しない。（出典: https://arxiv.org/html/2612.30946v1）
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: [arXiv HTML本文](https://arxiv.org/html/2612.30946v1)（著者、方法、結果、限界）および[arXiv書誌ページ](https://arxiv.org/abs/2612.30946)（提出日 2026-12-18）。

## 変更履歴

- 2026-12-22: 初回登録

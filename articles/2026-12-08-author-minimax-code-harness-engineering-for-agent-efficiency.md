---
name: "MiniMax Code: Harness Engineering for Agent Efficiency"
genre: "article"
url: "https://arxiv.org/html/2612.13801v1"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "数値は著者による評価結果で、独立検証ではない。ハーネス比較は単一スナップショットの実行で、著者らは評価器の限界、未登録の非劣性判定、タスクの開発時重複、価格表・ビルド時点の影響を制約として記載している。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TiagerBao/status/2132437509338705993"]
fetched_at: "2026-12-26T17:45:31.115014+00:00"
---

# MiniMax Code: Harness Engineering for Agent Efficiency

## テーマ

- MiniMax CodeにおけるコーディングエージェントのHarness設計と、トークン・人間の注意・再利用可能な能力の効率を扱う技術報告。

## 著者の主張

- 著者らは同じM4チェックポイントを8種のハーネスで230タスク評価し、MiniMax CodeはClaude Codeに対して生トークンを57.1%削減し、スコアは57.59%対58.18%だったと報告する。Codexに対する生トークン削減は3.0%。記事ではTool Search、プログラム式ツール呼び出し、キャッシュを意識したプレフィックス、圧縮・メモリ等の設計と評価手順も説明している。これらの数値・効果は著者らの報告である。

## 裏取り・注意点

- arXiv掲載の本文に実験条件、比較表、制約が記載されているため、技術知見を紹介する記事として採用。著者ら自身が、ハーネス比較は単一実行スナップショットであること、評価器の盲点、非劣性判定が事前登録されていない評価があること、評価タスクの開発時重複、価格表およびビルド時点の影響を挙げている。独立した再現・実用環境での有効性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv HTML: MiniMax Code: Harness Engineering for Agent Efficiency](https://arxiv.org/html/2612.13801v1)

## 変更履歴

- 2026-12-26: 初回登録

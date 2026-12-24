---
name: "HarnessTax: How Much Does the Harness Matter for Coding Agents?"
genre: "article"
url: "https://arxiv.org/abs/2612.05657"
published: "2026-12-03"
flags: ["unverified"]
risk_notes: "論文の実験結果は著者らの報告であり、この候補の精査では実験を独立に再現・検証していない。SWE-bench LiteとTerminal-Bench 2.0は各30題の抽出、Terminal-Bench 4.0はCPU課題を各1回実行など、論文記載の評価条件・制限がある。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/OLDPANN/status/2135775210980987186"]
fetched_at: "2026-12-24T02:47:01.725305+00:00"
---

# HarnessTax: How Much Does the Harness Matter for Coding Agents?

## テーマ

- コーディングエージェントで同じモデルを使っても、モデルを動かすハーネスによって費用やタスク成功率がどう変わるかを比較した研究。

## 著者の主張

- 著者らは8モデルをClaude Code、Codex、Piの3ハーネスで4ベンチマークに評価し、固定モデルでは成功率の差が小さい一方、費用には大きな差が出る場合があると報告している。例としてTerminal-Bench 4.0のClaude Fable 5ではClaude Codeの費用がPiの2.1倍で、成功率に統計的に検出可能な差はなかったという。Piは4ツール構成で全ベンチマークの費用・成功率パレート前線上にあったと著者らは述べる。追加費用の要因として、各モデル呼び出しで再送されるシステムプロンプト、ツール定義、蓄積コンテキストを挙げ、Codexのサブエージェント有効化はTerminal-Bench 2.0で費用を3倍にしたが成功率は改善しなかったと報告している。

## 裏取り・注意点

- arXivの論文ページで題名、著者、投稿日、要旨を確認。本文の比較数値や解釈は論文著者らによる実験報告で、独立実測として扱わない。評価条件にはサンプル数などの制約があり、結果の一般化には注意が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv:2612.05657 — HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657)

## 変更履歴

- 2026-12-24: 初回登録

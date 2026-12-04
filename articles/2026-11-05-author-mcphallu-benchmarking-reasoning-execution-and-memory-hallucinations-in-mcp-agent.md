---
name: "MCPHallu: Benchmarking Reasoning, Execution, and Memory Hallucinations in MCP Agents"
genre: "article"
url: "https://arxiv.org/abs/2611.07689"
published: "2026-11-05"
flags: []
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/satomatsuTV/status/2119954775668322415"]
fetched_at: "2026-12-04T05:17:41.912331+00:00"
---

# MCPHallu: Benchmarking Reasoning, Execution, and Memory Hallucinations in MCP Agents

## テーマ

- MCP環境で動作するエージェントの幻覚に関係する失敗を、推論・実行・メモリの3軸から分析するベンチマーク。論文は358タスクを36の本番MCPサーバー上で実行し、4種類の失敗リスクを設計したと説明する。

## 著者の主張

- 著者らは14のLLMエージェント、8ベンダーについて5,012軌跡を評価したと報告。全体平均スコアは0.642、達成不能な目標（Unreachable Goal）では平均0.458、合格率23.2%だったとしている。達成不能な目標でエージェントがツール呼び出しを続けたり、完了したと主張したりする傾向を指摘している。これらは論文の評価結果であり、独立に再測定した値ではない。

## 裏取り・注意点

- 論文の概要でタスク数、サーバー数、評価対象と数値を確認。論文からリンクされた公開リポジトリには、データセット構成、評価スクリプト、事前計算済み結果、再評価手順が記載されている。READMEは評価の再実行にDocker、APIキー、Python 3.10–3.13等を挙げる。論文・READMEの確認であり、コードの実行や評価の再現はしていない。論文ページとREADMEで機能の対応自然言語は確認できず、日本語対応は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2611.07689
公開リポジトリ: https://github.com/J1zz/mcp_hallu

## 変更履歴

- 2026-12-04: 初回登録

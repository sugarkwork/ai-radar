---
name: "LLM-as-a-Verifier"
genre: "eval"
url: "https://github.com/llm-as-a-verifier/llm-as-a-verifier"
repo: "llm-as-a-verifier/llm-as-a-verifier"
license: "MIT"
stars: 3391
language: "Python"
created: "2026-04-09"
updated: "2026-12-23"
forks: 292
open_issues: 36
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 118617
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された性能値はプロジェクト側の報告であり、独立検証ではない。APIキーが必要な実行例がある。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2136671864852226064"]
fetched_at: "2026-12-26T10:14:33.306365+00:00"
---

# LLM-as-a-Verifier

## 出来ること

- LLMを使って候補の比較・採点を行い、Best-of-N選択やエージェントの進捗追跡に使うフレームワーク。READMEには画像候補の比較、ベンチマーク例も記載されている。

## 目的・背景

- READMEは、細かな採点、LLMのスコアトークンの確率分布の利用、評価の反復と基準の分解によるフィードバックを、テスト時スケーリング・進捗追跡・強化学習に活用する設計として説明している。

## 依存関係

- READMEの実行例では、DeepSeekまたはVertexのAPIキー、あるいはlogprobsを返すOpenAI互換サーバーを利用する。用途やバックエンドにより必要条件が異なる。

## 実行条件

- README記載のインストール方法は `pip install llm-verifier` またはクローン先で `pip install -e .`。Quickstartでは `.env` に `DEEPSEEK_API_KEY` または `VERTEX_API_KEY` を設定する例がある。ベンチマークやTinker例では別のAPIキーを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install llm-verifier` 後、`llm_verifier.select(problem=..., candidates=..., criteria=...)` で候補を採点して最良候補のindexを取得する。`compare` は候補ペアの報酬、`track` は手順ごとの進捗採点に使う例がREADMEにある。

## 変更履歴

- 2026-12-26: 初回登録

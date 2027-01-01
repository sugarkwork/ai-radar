---
name: "Context Engineering"
genre: "agent-framework"
url: "https://github.com/aws-samples/sample-context-engineering"
repo: "aws-samples/sample-context-engineering"
license: "Apache-2.0"
stars: 8
language: "Python"
created: "2026-09-15"
updated: "2026-11-17"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 21
size_kb: 3268
archived: false
flags: ["unverified"]
risk_notes: "READMEは本番利用向けではないと明記しています。トークン削減率・精度などの数値はリポジトリ作者のベンチマーク報告で、独立実測ではありません。個別プラグインの依存関係や実行条件は、添付READMEの範囲では完全には確認できません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/twryunosuke/status/2138928264416559321"]
fetched_at: "2027-01-01T10:29:31.320954+00:00"
---

# Context Engineering

## 出来ること

- LLMエージェント向けに、関連性フィルタリング、段階的なツール情報開示、コンテキストグラフの3手法を提供します。READMEではStrands Agents、LangChain／LangGraph、Hermes Agent向けプラグインと、OpenCode向けプラグインを案内しています。

## 目的・背景

- 会話履歴が増えても、現在の作業に必要な情報をコンテキストに残し、背景情報は必要に応じて参照できるようにすることを目的としています。READMEは、実セッションの分析を設計背景として挙げています。

## 依存関係

- 共有コアのcontext-coreを使用します。README記載の導入例では、Strandsにstrands-agents、LangChain／LangGraphにlangchain・langgraph・langchain-aws、Hermesにソースから導入するhermes-agentが必要です。プラグインはPyPI未公開と記載されています。

## 実行条件

- READMEは実験・ベンチマーク・学習用とし、本番利用には独立したセキュリティレビュー、インフラ強化、用途に応じたテストが必要としています。OpenCodeは1.18.34で検証済み、LangGraphプラグインはREADME記載のバージョン範囲でテスト済みとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、利用するフレームワークに対応したcontext-coreと各プラグインをpip install -eで導入します。READMEの導入例と各フレームワーク別ガイドに沿って、個別または複数の手法をエージェントへ組み込みます。

## 変更履歴

- 2027-01-01: 初回登録

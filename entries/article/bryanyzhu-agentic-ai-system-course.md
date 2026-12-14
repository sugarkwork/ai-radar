---
name: "Agentic System Course"
genre: "article"
url: "https://github.com/bryanyzhu/agentic-ai-system-course"
repo: "bryanyzhu/agentic-ai-system-course"
license: "MIT"
stars: 804
language: "JavaScript"
created: "2026-05-23"
updated: "2026-06-22"
forks: 114
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 664
archived: false
flags: ["unverified"]
risk_notes: "READMEの最終行は「See LICENSE. The course」で途切れており、コース内容へのライセンス適用範囲はこの資料から確認できない。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/Ryrenz/status/2121544925330162056"]
fetched_at: "2026-12-14T16:40:21.261002+00:00"
---

# Agentic System Course

## 出来ること

- 本番向けAIエージェントの設計・構築・運用に関する22章のコース。記憶と状態、計画、複数エージェントへの委任、MCP等の外部接続、バックエンド、可観測性、コスト・遅延、安全性、運用、自己進化などの設計テーマとトレードオフを扱う。READMEによると、組み込みの `agentic-system-reviewer` skillは、PRD、設計文書、実装計画、エージェントコードをコースに照らしてレビューし、対象の規模・用途を判定して関連章を選択したうえで、重大度、根拠、コースの引用、修正案を含む報告を作成する。

## 目的・背景

- 特定のエージェントフレームワークの手順に依存せず、長く使える設計上の論点や選択肢を学ぶためのコース。READMEは、完成プロジェクトを段階的に作るチュートリアルではなく、設計の骨子を提示し、具体的な実装は利用者の技術スタックに合わせてAIパートナーと補う形式だと説明している。OpenCode、Hermes Agent、OpenClaw、Paperclipは参考システムとして挙げられている。

## 依存関係

- READMEは特定の技術スタックに結び付けていない。学習時にはIDEとClaude CodeまたはCodexなどのAIエージェントを使う方法が案内されている。

## 実行条件

- README記載の開始方法は、リポジトリをクローンしてIDEでコース内容を開き、AIエージェントをプロジェクトルートに向けること。組み込みskillの自動読込方法はClaude Codeについて説明され、Codex利用者には公式skill-creator skillを使った移植を案内している。4つの参考リポジトリを取得する場合は任意で `./setup.sh` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをクローンし、IDEで開く。2. AIエージェントをプロジェクトルートに向け、学びたい章について質問例を使う。3. プロジェクト設計を進める場合はCh.22の設計キャンバスをAIエージェントと確認する。参考実装を手元で調べる場合のみ、任意で `./setup.sh` を実行する。

## 変更履歴

- 2026-12-14: 初回登録

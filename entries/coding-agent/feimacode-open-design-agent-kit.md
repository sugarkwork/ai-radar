---
name: "Feima Design"
genre: "coding-agent"
url: "https://github.com/feimacode/open-design-agent-kit"
flags: ["unverified"]
risk_notes: "ブラウザー検査やデザイン品質の改善はREADMEにおける作者の説明。改善率の定量的な根拠は記載されていない。"
repo: "feimacode/open-design-agent-kit"
stars: 1288
forks: 150
open_issues: 38
size_kb: 43483
language: "HTML"
created: "2026-09-19"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/naka_1717/status/2133457172386152943"]
fetched_at: "2026-12-25T06:17:56.085259+00:00"
---

# Feima Design

## 出来ること

- Copilot Chat、Claude Code、Codexなどにデザイン用スキル、ブランドのデザイントークン、作例を組み込む。既存の作例を複製して変更する手順や、プロジェクトのコンポーネントを参照してプロトタイプを作る手順を提供する。

## 目的・背景

- 既存のコーディングエージェントのチャットから、ランディングページ、ダッシュボード、スライドなどを制作するためのキット。Open Designの設計資産と制作手順を利用し、成果物をワークスペース内の通常のファイルとして保存する。

## 依存関係

- 利用するエージェントと導入経路に応じて構成が異なる。Codexでは.agents/skillsとMCP、Claude Codeではスキルと同梱MCPサーバーを利用する。CLI導入にはnpxを使用する。

## 実行条件

- READMEでは既存エージェントのモデルとファイル操作機能を利用すると説明している。デスクトップアプリ、常駐デーモン、追加APIキーは不要としている。Claude Desktop向けにはNode.js不要の.mcpb拡張も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトで `npx @feimacode/open-design-agent-kit init` を実行し、Claude CodeまたはCodexを設定する。導入後、エージェントのチャットで作成したい画面を指示する。Cursor等向けには `npx @feimacode/open-design-agent-kit-mcp` の導入経路もある。

## 変更履歴

- 2026-12-25: 初回登録

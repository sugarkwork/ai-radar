---
name: "DesignTaste"
genre: "link-inspiration"
url: "https://github.com/ethanplusai/designtaste"
repo: "ethanplusai/designtaste"
license: "MIT"
stars: 401
language: "JavaScript"
created: "2026-12-03"
updated: "2026-12-17"
forks: 45
open_issues: 5
commits_30d: 48
commit_cadence: "daily"
commits_90d: 48
size_kb: 161509
archived: false
flags: ["unverified"]
risk_notes: "「千篇一律なデザインを防ぐ」などの効果はREADME上の作者の説明で、独立した実測結果ではない。MCPの利用にはGitHubサインインで発行するトークンが必要。利用者の端末での動作は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130988487167865211"]
fetched_at: "2026-12-28T02:48:54.219728+00:00"
---

# DesignTaste

## 出来ること

- READMEによると、274以上の厳選サイトを掲載する公開インスピレーションライブラリと、実サイトを参考にデザインするエージェント向けスキルを提供する。スキルは参考候補の提示、文字・余白・色などの調査、参考技法を使った制作、デスクトップとスマートフォンでの初期画面確認、BRAND.mdとブランドページの作成を行う手順を説明している。MCP単体でのサイト検索や、保存リスト・ムードボードの作成にも対応するとREADMEに記載されている。

## 目的・背景

- 作者は、エージェントが既定のデザインに寄りがちな課題に対し、実在サイトを集めて観察し、構成や視線誘導などの技法を参考にする方法を提示している。効果に関する説明はREADMEに記載された作者の主張であり、独立した評価結果ではない。

## 依存関係

- READMEでは、スタイル抽出スクリプトにNodeとPlaywrightが必要とされている。MCP接続にはDesignTasteのトークンをクライアント環境変数 DESIGNTASTE_MCP_TOKEN に設定する手順が記載されている。

## 実行条件

- READMEのバッジにNode 22以上と記載。Claude Codeではプラグインマーケットプレイス経由、Codex・Cursor・Gemini CLI・OpenCodeなどでは skills CLI 経由でスキルを追加する手順がある。MCP利用にはGitHubサインイン後に発行する無料トークンが必要で、READMEには1アカウントあたり1トークン、90日で失効、UTC分あたり60メッセージ・UTC日あたり1,000メッセージの上限が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応エージェントで `npx skills add ethanplusai/designtaste` を実行する。MCPを使う場合はDesignTasteにサインインしてトークンを作成し、`DESIGNTASTE_MCP_TOKEN` としてクライアント環境に設定して再起動する。READMEはCodex向けに `codex mcp add designtaste --url https://designtaste.wtf/api/mcp/ --bearer-token-env-var DESIGNTASTE_MCP_TOKEN` も案内している。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "freee-mcp"
genre: "mcp-server"
url: "https://github.com/freee/freee-mcp"
repo: "freee/freee-mcp"
license: "Apache-2.0"
stars: 533
language: "TypeScript"
created: "2025-01-29"
updated: "2026-12-18"
forks: 58
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 10917
archived: false
flags: ["unverified"]
risk_notes: "元投稿が案内する解説先（t.co/IC5h7tvS65）は未確認です。以下の手順は公式READMEの記載に基づき、実用性・再現性は独立に確認していません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/TakeshiYonese/status/2121212337701134642"]
fetched_at: "2026-12-21T04:19:10.336759+00:00"
---

# freee-mcp

## 出来ること

- freee-mcpはfreee公式のMCPサーバーとAgent Skills。READMEでは、Agent SkillsがAPIリファレンスと操作レシピをAI Agentのコンテキストに提供し、MCPサーバーがfreee APIの認証・リクエスト検証・呼び出しを担当すると説明されています。

## 目的・背景

- freee APIをAI Agentから操作するためのMCPサーバーとAgent Skillsを提供します。READMEは、Skillsのリファレンスやレシピを参照してAPI操作をガイドする仕組みを説明しています。

## 依存関係

- Claude／Claude Desktopでのスキル利用には、README記載のスキルアップロード手順を利用できます。コーディングエージェント向けには`npx skills add freee/freee-mcp`、GitHub CLI向けには`gh skill install freee/freee-mcp freee-api-skill`の手順も記載されています。

## 実行条件

- READMEによると、Claude／Claude Desktopでは「カスタマイズ」から「スキル」を開き、最新版の`freee-api-skill.zip`をダウンロードしてアップロードします。freee API利用時のアカウントや契約条件は接続するAPI・環境により異なり、READMEには一部APIで対応環境、OAuthクライアント、契約プラン、利用者権限が必要とあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude／Claude Desktopで「カスタマイズ」→「スキル」を開き、README掲載の最新版リンクから`freee-api-skill.zip`をダウンロードしてアップロードします。バージョンを選ぶ場合はREADME記載のReleasesページを参照します。

## 変更履歴

- 2026-12-21: 初回登録

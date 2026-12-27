---
name: "Figma MCP Server Guide"
genre: "mcp-server"
url: "https://github.com/figma/mcp-server-guide"
repo: "figma/mcp-server-guide"
license: "unknown"
stars: 2667
language: "Python"
created: "2025-08-05"
updated: "2026-12-17"
forks: 253
open_issues: 17
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 29
size_kb: 1392
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、Starterプランまたは有料プランのView/Collab seatは月最大6回のツール呼び出しと説明されています。Write to the canvasはリモートサーバー限定で、現在ベータ期間中は無料、将来は従量課金予定と記載されています。料金・利用条件は変更される可能性があり、実環境での動作は確認していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Ryrenz/status/2131555582444257636"]
fetched_at: "2026-12-27T13:53:48.256336+00:00"
---

# Figma MCP Server Guide

## 出来ること

- READMEによると、Figma MCP serverはFigmaのデザイン情報やコンテキストをAIエージェントに提供します。機能として、選択したフレームからのコード生成、変数・コンポーネント・レイアウト情報の取得、Code Connectの利用、画像生成、リモートサーバーでのキャンバスへの書き込み、WebページからFigmaデザインへの変換（段階的に提供中）が挙げられています。これらの機能説明はREADMEの記載であり、独立した動作検証ではありません。

## 目的・背景

- Figmaのデザインファイルから情報やコンテキストを取得し、AIエージェントによるコード生成やデザイン作業に利用するためのMCP serverの案内です。

## 依存関係

- MCPに対応したクライアントが必要です。READMEにはVS Code、Cursor、Claude Code、Gemini CLI、およびStreamable HTTPに対応する他のエディター向けの接続方法があります。VS CodeではGitHub Copilotの有効化が必要と記載されています。

## 実行条件

- 接続先は https://mcp.figma.com/mcp です。利用プランやseat種別により読み取りツールの呼び出し制限が異なります。Figma MCP serverの利用と関連リソースにはFigma Developer Termsが適用され、READMEではskillsをベータ機能と説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するMCPクライアントの設定にFigma MCP server（https://mcp.figma.com/mcp）を追加します。VS Codeではコマンドパレットから「MCP:Add Server」を選び、HTTPを指定してURLとserver ID「figma」を入力します。接続後、Figmaでフレームまたはレイヤーのリンクをコピーし、そのURLをクライアントに渡して実装を依頼します。READMEによると、クライアントはリンク先へ移動するのではなく、MCP serverが対象を識別するためのnode-idを抽出します。

## 変更履歴

- 2026-12-27: 初回登録

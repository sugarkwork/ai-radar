---
name: "YouTube Research Skills for AI Agents"
genre: "coding-agent"
url: "https://github.com/TubeLabHQ/youtube-research-skills"
repo: "TubeLabHQ/youtube-research-skills"
license: "MIT"
stars: 1845
language: "JavaScript"
created: "2026-11-04"
updated: "2026-12-16"
forks: 220
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 48
size_kb: 2576
archived: false
flags: ["unverified"]
risk_notes: "The README says some skills require TubeLab’s paid plan for best results and that searches and niche analyses cost credits. Exact plan requirements and credit costs are not specified here. The stated capabilities and results have not been independently verified."
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124465468299677851"]
fetched_at: "2026-12-27T02:15:05.656738+00:00"
---

# YouTube Research Skills for AI Agents

## 出来ること

- READMEによると、ニッチ調査、トレンド分析、動画構成分析、タイトル・サムネイル案、チャンネル分析、収益化リスク確認、スポンサー候補探しなどのYouTube研究ワークフローをAIエージェントから利用できます。READMEは、数値はツール応答に基づき、調査結果にはチャンネルや動画の情報を付けると説明しています。これらの機能や結果は独立検証されていません。

## 目的・背景

- READMEでは、専門家の判断手順や注意点、作成するレポートを短いskillファイルにまとめ、利用者自身のエージェントとTubeLabアカウント経由で実行する構成と説明しています。

## 依存関係

- README記載の通常構成ではTubeLab MCPへの接続が必要です。利用クライアントによってOAuth、TubeLab APIキー、またはクライアント内の接続設定を使います。TubeLabなしで使う場合は、READMEの「Fork it without TubeLab」手順を参照するよう案内されています。

## 実行条件

- README記載のインストール方法は `npx skills add TubeLabHQ/youtube-research-skills` です。Claude Code、Cursor、OpenAI Codex、GitHub Copilot、Gemini CLI、Windsurf、VS Code、Grok Buildなど、Agent Skills仕様に対応するエージェントで利用できるとREADMEは説明しています。MCP接続後、検索とニッチ分析にはクレジットがかかり、チャンネル・動画・トランスクリプト・コメントの読み取りは無料と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`npx skills add TubeLabHQ/youtube-research-skills` でskillを導入し、利用クライアントから `https://public-api.tubelab.net/mcp` にTubeLab MCPを接続して認証することです。Claude CodeではREADMEにプラグイン経由の導入方法も記載されています。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "Illustrator MCP Server"
genre: "mcp-server"
url: "https://github.com/ie3jp/illustrator-mcp-server"
repo: "ie3jp/illustrator-mcp-server"
license: "MIT"
stars: 288
language: "TypeScript"
created: "2026-03-23"
updated: "2026-12-22"
forks: 39
open_issues: 7
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 5461
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122328770023432700"]
fetched_at: "2026-12-22T02:30:49.828779+00:00"
---

# Illustrator MCP Server

## 出来ること

- 公式READMEによると、Adobe Illustratorのデザインデータを読み取り、操作し、書き出すためのMCPサーバー。ClaudeなどのAIアシスタントからIllustratorを操作し、デザイン情報の抽出、印刷用データの確認、アセットの書き出しに使える。READMEは組み込みツール数を66としている。

## 目的・背景

- Illustratorの作業をAIアシスタントとの自然言語でのやり取りを通じて行うためのサーバーとして説明されている。README内のギャラリー作品について、作者はClaudeとの会話だけで作成し、手動のIllustrator操作はしていないと記載している。

## 依存関係

- Claude CodeおよびClaude Desktopのnpx導入手順ではNode.js 20以上が必要。Illustrator 2024（v28）以降は検証済み、2020〜2023（v24〜v27）は動作が期待されるが未検証とREADMEに記載。

## 実行条件

- READMEの対応環境表示はmacOSとWindows。Illustrator CC 2024以降とMCP互換を掲げている。Claude Desktopの拡張機能として配布される.mcpbは自動更新されないと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex CLIではNode.js 20以上を用意し、`codex mcp add illustrator -- npx -y illustrator-mcp-server@latest` を実行して追加する。初回起動時にnpxのダウンロードがタイムアウトする場合は、`~/.codex/config.toml` の `[mcp_servers.illustrator]` に `startup_timeout_sec = 60` を追加する。Claude Codeでは `claude mcp add illustrator-mcp -- npx -y illustrator-mcp-server@latest`。Claude DesktopではGitHub Releasesから.mcpbを取得し、Settings → ExtensionsにドロップしてInstallする。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "Tripo Studio MCP"
genre: "mcp-server"
url: "https://github.com/Tripo-Developer/Tripo-Studio-MCP"
repo: "Tripo-Developer/Tripo-Studio-MCP"
license: "unknown"
stars: 46
language: "Python"
created: "2026-11-10"
updated: "2026-12-03"
forks: 4
open_issues: 6
commits_30d: 30
commit_cadence: "daily"
commits_90d: 30
size_kb: 193
archived: false
flags: ["unverified"]
risk_notes: "生成・編集はTripo Studioアカウントの権限と利用可能なクレジットに依存する。ライセンスは取得した資料で確認できず不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/BeyondTheBoxCN/status/2129146258573140098"]
fetched_at: "2026-12-06T06:43:59.174444+00:00"
---

# Tripo Studio MCP

## 出来ること

- 公式READMEによると、Tripo Studio MCPはCodex、Claude Code、CursorなどのMCP対応クライアントからTripo Studioを利用するための接続先。テキストプロンプト、単一画像、複数視点からの3Dモデル生成、テクスチャやUV展開、リメッシュ、部品編集、リギング、モーション適用、プレビュー・ダウンロード、ファイルのインポート・エクスポートを案内している。

## 目的・背景

- AIエージェントからTripo Studioのモデル生成・編集・出力ワークフローを利用するためのMCP接続とSkillを提供する。生成・編集にはStudioアカウントの権限と利用可能なクレジットが必要とREADMEに記載。

## 依存関係

- Skillの導入手順にはNode.js 22.20以降が必要。接続先は https://msapi.tripo3d.ai/mcp で、OAuthを使う。READMEはAPIキーやClient IDは不要としている。

## 実行条件

- README記載の手順は、プロジェクトディレクトリで `npx skills add Tripo-Developer/Tripo-Studio-MCP --skill tripo-studio-mcp` を実行してSkillを導入し、MCP対応クライアントから接続先へOAuth接続してアカウントを認可する流れ。利用にはTripo Studioアカウント権限と利用可能なクレジットが関係する。ここでは実際の導入・接続は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: 1) Node.js 22.20以降の環境で `npx skills add Tripo-Developer/Tripo-Studio-MCP --skill tripo-studio-mcp` を実行。2) クライアントで `https://msapi.tripo3d.ai/mcp` にOAuth接続してアカウントを認可。3) 新しい会話で読み取り専用の依頼を行い、ツール接続を確認する。

## 変更履歴

- 2026-12-06: 初回登録

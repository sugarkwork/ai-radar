---
name: "JustLend MCP Server（full, read + write）"
genre: "mcp-server"
url: "https://docs.justlend.org/ai_support/mcp_server/"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "記事記載の手順と機能は公式ドキュメント上の説明であり、こちらでは実用性・再現性を確認していない。説明される機能には資産の供給・借入・送金など書き込み操作が含まれるため、利用時は対象ネットワーク、署名者、操作内容を個別に確認すること。"
type: "article"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/SlimMaxOnChain/status/2120639707193237943"]
fetched_at: "2026-12-20T19:41:44.396725+00:00"
---

# JustLend MCP Server（full, read + write）

## テーマ

- JustLend向けMCPサーバーの公式リファレンス。AIエージェントからJustLendおよびTRONの機能を利用するための、導入・設定・ツール仕様を説明する。

## 著者の主張

- JustLend公式ドキュメントは、このサーバーがJustLend V1/V2の市場・口座情報の取得や貸借操作、エネルギーレンタル、TRONの各種機能をMCPツールとして提供すると説明している。これはドキュメントの機能説明であり、独立した動作実測ではない。

## 裏取り・注意点

- 同じJustLend公式ドキュメント内に、GitHubからの取得、npm install、ビルド、Claude Desktop・Claude Code・Cursorの設定例が掲載されている。推奨Node.js版は24.22.3。ドキュメントはローカルstdio接続とHTTP/SSE接続を区別し、HTTPモードではMCP_API_KEYが必須と説明する。また、ウォレット署名は暗号化agent-wallet方式を案内し、旧browser bridgeは無効としている。ツール一覧には読み取り専用と書き込み操作の両方がある。ここでは手順の再現や実機動作を確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- JustLend公式ドキュメント「JustLend MCP Server (full, read + write)」 https://docs.justlend.org/ai_support/mcp_server/

## 変更履歴

- 2026-12-20: 初回登録

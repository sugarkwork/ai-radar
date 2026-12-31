---
name: "MCP公式仕様：トランスポートとStreamable HTTPのセキュリティ要件"
genre: "mcp-server"
url: "https://modelcontextprotocol.io/specification/2025-11-25/basic/transports"
published: "2025-11-25"
flags: ["unverified"]
risk_notes: "投稿本文のnpm最新版は未修正という記述は、2026-12-30に1.2.30が公開されたとの更新情報と食い違う。配布版の現状やCVEの詳細はこの仕様ページの記述ではないため、本記事の説明として扱わない。仕様上、Origin検証はMUSTだが、localhostへのbindと認証はSHOULDであり、投稿本文の「3点すべて必須」は正確でない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/imanari_satoshi/status/2138266465694519747"]
fetched_at: "2026-12-31T19:09:39.786409+00:00"
---

# MCP公式仕様：トランスポートとStreamable HTTPのセキュリティ要件

## テーマ

- MCPの標準トランスポートであるstdioとStreamable HTTPの仕組み、およびHTTPサーバー実装時のセキュリティ要件。

## 著者の主張

- 公式仕様はstdioではクライアントがサーバーを子プロセスとして起動して標準入出力で通信すると説明する。Streamable HTTPでは、サーバーがHTTPエンドポイントで接続を受け付ける。HTTP実装について、Originヘッダーの検証はMUST、ローカル実行時にlocalhost（127.0.0.1）だけへbindすることと全接続への適切な認証はSHOULDとしている。

## 裏取り・注意点

- 仕様本文で確認できる要件を記載した。投稿本文の「HTTP待受の3点すべてが必須」という説明とは異なり、仕様ではOrigin検証のみMUSTで、localhostへのbindと認証はSHOULD。仕様の説明はプロトコル要件であり、特定のUI-TARSパッケージやCVEの影響・修正状況を検証するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Model Context Protocol公式仕様『Transports』（2025-11-25版）。

## 変更履歴

- 2026-12-31: 初回登録

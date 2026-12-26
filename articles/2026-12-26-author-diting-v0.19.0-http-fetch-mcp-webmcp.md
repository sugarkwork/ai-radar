---
name: "Diting v0.19.0のローカル利用メモ：HTTP fetch・組み込みMCP・WebMCP"
genre: "article"
url: "https://github.com/yinnho/diting/discussions/120"
published: "2026-12-26"
flags: ["unverified"]
risk_notes: "記事の説明と手順は作者の記述であり、独立した実機検証は未確認（unverified）。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/aginxbrowser/status/2136755984638833014"]
fetched_at: "2026-12-26T10:06:15.633910+00:00"
---

# Diting v0.19.0のローカル利用メモ：HTTP fetch・組み込みMCP・WebMCP

## テーマ

- Diting v0.19.0をローカルで使う手順。インストール後、HTTP APIでページ取得・検索を行い、組み込みのstdio MCPサーバーをクライアントに設定し、WebMCPツールを利用する流れを紹介する。

## 著者の主張

- 作者は、記事のコマンドがv0.19.0のREADMEおよびインストール済みCLIの確認内容に合致すると述べている。HTTP APIの既定bind先は127.0.0.1:8089、組み込みMCPはNode.js不要で、WebMCPは既定で有効との説明。

## 裏取り・注意点

- 記事には、`diting`起動後に`/health`、`/fetch`、`/search`へcurlでアクセスする例、`diting setup --list`や`--dry-run`/`--print`を使う設定確認、`diting mcp`の手動設定例、`diting_webmcp_list`と`diting_webmcp_call`の利用案内がある。作者はプライベート/ループバック宛てfetchは`--allow-private-network`なしではブロックされると記している。これらは記事本文で確認した手順・説明であり、今回独立した実行検証はしていない（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者本人のGitHub Discussion「Local setup note: HTTP fetch, diting mcp, and WebMCP on v0.19.0」。記事内に対象リポジトリへのリンクあり。

## 変更履歴

- 2026-12-26: 初回登録

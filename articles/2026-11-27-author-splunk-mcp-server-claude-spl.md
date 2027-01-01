---
name: "Splunk 公式 MCP Server を導入して Claude から SPL を書かずにログ調査してみた"
genre: "article"
url: "https://dev.classmethod.jp/articles/splunk-mcp-server/"
published: "2026-11-27"
flags: ["unverified"]
risk_notes: "CloudTrail の件数や検索例、権限設定の結果は記事著者による環境での報告で、独立した再現確認はしていない。記事は Splunk Cloud Platform（Victoria Experience）と v1.3.0 の構成を扱う。Splunk の公式リリースノートでは v1.3.0 に SPL2 対応などが記載されているが、記事中の環境での結果を独立に保証するものではない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/connect24h/status/2126197471584108746"]
fetched_at: "2027-01-01T02:39:04.139326+00:00"
---

# Splunk 公式 MCP Server を導入して Claude から SPL を書かずにログ調査してみた

## テーマ

- Splunk MCP Server v1.3.0 を Splunk Cloud Platform に導入し、Claude Desktop から自然言語で CloudTrail を調査する手順と、MCP 接続ユーザーの権限を絞る際の確認点を紹介する記事。

## 著者の主張

- 著者は、index 一覧で件数が 0 と表示された場合でも `tstats` で直近 30 日を集計すると `main` などにデータが見つかった例を報告している。また、専用ユーザーとロールの作成、許可 index と `mcp_tool_execute`・`search` の設定、許可 index と対象外 index の両方を実際に検索して確認する手順を紹介。これらの検索結果や有効性は著者の検証環境での報告。

## 裏取り・注意点

- 記事本文に公開日、検証環境、導入手順が記載されている。著者が示す環境は Splunk Cloud Platform（Victoria Experience）、Splunk MCP Server v1.3.0、Claude Desktop、CloudTrail（`index=aws`）。Splunk の公式リリースノートも v1.3.0 のリリースと `splunk_run_query` の SPL2 対応などを記載している。記事の検索結果そのものは著者の報告であり、独立実測・再現確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://dev.classmethod.jp/articles/splunk-mcp-server/ ; Splunk MCP Server v1.3 リリースノート: https://help.splunk.com/en/splunk-cloud-platform/mcp-server-for-splunk-platform/1.3/mcp-server-release-notes

## 変更履歴

- 2027-01-01: 初回登録

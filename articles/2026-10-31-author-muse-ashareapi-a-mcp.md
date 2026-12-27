---
name: "MuseからashareapiのA株データMCPへ接続する手順"
genre: "mcp-server"
url: "https://ashareapi.com/docs/guides/muse-mcp/"
published: "2026-10-31"
flags: ["unverified"]
risk_notes: "接続・データ取得・手順の再現性は独立検証していない（unverified）。案内元自身の記述によるとMuseはCustom Connectorから遠隔MCPに接続し、Bearer認証にはashareapi API Keyが必要。価格・利用枠も案内元記載であり、現行条件は定价ページで要確認。記事はデータを研究用途とし、投資助言ではないとしている。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2137026668548215079"]
fetched_at: "2026-12-27T17:57:36.238346+00:00"
---

# MuseからashareapiのA株データMCPへ接続する手順

## テーマ

- MuseのCustom Connectorを使い、ashareapiの遠隔MCP経由でA株の行情・財務・K線データを照会する設定手順。

## 著者の主張

- 記事は、MuseのSettings → ConnectorsからCustom Connectorを作成し、`https://api.ashareapi.com/mcp`、Streamable HTTP、`Authorization: Bearer <API Key>`を設定すると、`ashare_quote`、`ashare_finance`、`ashare_kline`などのツールを利用できると案内している。スマートフォンやMacから利用でき、ローカルサーバーは不要としている。

## 裏取り・注意点

- 公式ガイド本文に設定値、接続後のツール確認例、401・ツール非表示・タイムアウト時の対処が掲載されている。接続や取得結果は独立検証していない（unverified）。API Keyが必要で、利用枠・料金は記事記載のプランによる。記事は読み取り専用のデータ照会・研究整理を用途とし、投資助言ではないと明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- ashareapi公式ガイド「Muse 接入 A 股数据」: https://ashareapi.com/docs/guides/muse-mcp/

## 変更履歴

- 2026-12-27: 初回登録

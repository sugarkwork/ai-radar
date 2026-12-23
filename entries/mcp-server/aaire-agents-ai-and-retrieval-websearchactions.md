---
name: "WebSearchActions"
genre: "mcp-server"
url: "https://github.com/AAIRE-Agents-AI-and-Retrieval/websearchactions"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は約671万ドメインと記載。READMEは7,941,993ウェブサイトと記載しており、数値と集計単位が異なる。 READMEの登録サイト数は7,941,993件、確認・注釈済みコアは130,484件。元投稿の約671万ドメインとは数値が異なる。"
repo: "AAIRE-Agents-AI-and-Retrieval/websearchactions"
stars: 2
forks: 0
open_issues: 0
size_kb: 523
language: "Python"
created: "2026-12-13"
updated: "2026-12-17"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/rS_alonewolf/status/2133930030078321091"]
fetched_at: "2026-12-23T10:29:28.993635+00:00"
---

# WebSearchActions

## 出来ること

- select_sites(query, k, genre, language) で情報要求に合うコアサイトを順位付けする。search_site(site_id_or_url, query) はサイトの検索URLテンプレートを使い、検索結果ページのテキストとリンクを返す。READMEによると取得テキストは信頼できない外部入力としてマークされる。

## 目的・背景

- 一般的なWeb検索に加え、各サイトの検索機能をエージェントから利用するためのレジストリと検索先選択のベンチマークを提供する。著者は583クエリでLLM再ランキングのnDCG@10を0.669、BM25を0.276と報告している。これはサイト選択の評価値であり、検索結果全体の品質を直接示すものではない。

## 依存関係

- READMEではPython 3.12とuvを使用する。MCP利用時はuv sync --extra mcpを実行する。初回利用時にHugging Faceから公開データを取得するか、--dataでローカルフォルダーを指定する。dense・rerankには設定に応じてOpenAI互換エンドポイントを使用する。

## 実行条件

- ローカルMCPはstdioまたはstreamable HTTPで起動できる。README記載のホスト型MCPはレート制限付き研究サービス。検索ページ取得はrobots.txtに従い、ホストごとに毎秒1リクエストまでと説明されている。コードはMIT、データはCC BY 4.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ内で uv sync --extra mcp を実行する。CLIは uv run wsa-mcp select "birth records of mountain gorilla families" -k 5 で検索先を選ぶ。MCPは uv run wsa-mcp serve で起動する。Claude Codeからホスト型を使う場合は claude mcp add --transport http websearchactions https://websearchactions.ourrs.eu/mcp と設定する。

## 変更履歴

- 2026-12-23: 初回登録

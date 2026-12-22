---
name: "Open-WebSearch"
genre: "mcp-server"
url: "https://github.com/Aas-ee/open-webSearch"
repo: "Aas-ee/open-webSearch"
license: "Apache-2.0"
stars: 1953
language: "TypeScript"
created: "2025-06-20"
updated: "2026-11-14"
forks: 198
open_issues: 23
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 1112
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/THEROARINGSIGGY/status/2122329689326776468"]
fetched_at: "2026-12-22T02:26:05.396409+00:00"
---

# Open-WebSearch

## 出来ること

- 公式READMEによると、複数の検索エンジンを使ったウェブ検索、構造化された検索結果の返却、記事本文の取得に対応する。MCPサーバー、CLI、ローカルデーモンとして利用できる。対応検索エンジンにはBing、Baidu、DuckDuckGo、Exa、Braveなどが記載されている。

## 目的・背景

- READMEは、APIキーなしでライブ検索とコンテンツ取得を行うツールとして説明している。Skillはセットアップや利用を案内する層であり、MCP、CLI、ローカルデーモンと組み合わせて使うものと説明されている。

## 依存関係

- 提示されたREADMEの範囲では、必要なNode.jsなどのバージョン条件や依存パッケージの詳細は確認できない。READMEにはnpm経由の実行・インストール例がある。

## 実行条件

- READMEには `npm run build` でビルドし、`npm run serve` でローカルデーモンを起動、`npm run status -- --json` で状態確認する例がある。グローバルインストール後は `open-websearch serve` と `open-websearch status --json` を使う例も示されている。MCP用途の例は `npx open-websearch@latest`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のローカルデーモン手順: `npm run build`、続けて `npm run serve`、状態確認に `npm run status -- --json`。CLI検索例は `npm run search:cli -- "open web search" --json`。MCPサーバーのNPX例は `npx open-websearch@latest`。これらはREADME記載の手順であり、この候補の実機での動作確認を示すものではない。

## 変更履歴

- 2026-12-22: 初回登録

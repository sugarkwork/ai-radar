---
name: "qc-meteo"
genre: "mcp-server"
url: "https://github.com/xiaoguo123456/qc-meteo"
repo: "xiaoguo123456/qc-meteo"
license: "MIT"
stars: 198
language: "Python"
created: "2026-12-14"
updated: "2026-12-15"
forks: 4
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 1270
archived: false
flags: ["unverified"]
risk_notes: "READMEはTokenを無料で取得できると説明しているが、利用上限や継続条件は記載されていない。サービスへの登録やAPI呼び出しは未実施。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/KOF97AI/status/2134579406857269646"]
fetched_at: "2026-12-21T03:44:05.289858+00:00"
---

# qc-meteo

## 出来ること

- 公式READMEでは、中国の都市天気・気象警報、ECMWF IFS/AIFS・NOAA GFS・CMA GRAPESの予報、ECMWF 51メンバーの集合予報、ERA5の歴史データを扱うAPIを案内している。REST API、CLI、Agent Skill、7ツールを備えるRemote MCP Serverを提供すると説明している。これらはREADMEに記載された機能であり、サービスの応答やデータ品質を独立に実測したものではない。

## 目的・背景

- READMEは、開発者やAI Agent、気象・再生可能エネルギー分野で利用できる気象データ接続手段として紹介している。

## 依存関係

- READMEはCLIを「零依赖」と記載し、Python 3.8+のバッジを掲げている。依存関係の詳細はここでは確認できない。

## 実行条件

- README記載のCLI導入方法は、インストールスクリプトを使う方法とGitHubからpipで導入する方法。利用には専用Tokenが必要とされ、READMEではウェブページでメール登録・ログインして取得する手順を案内している。Remote MCPはMCPクライアント設定にサーバーURLとTokenを指定する例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、1) 案内ページでTokenを取得、2) `pip install "git+https://github.com/xiaoguo123456/qc-meteo.git"` でCLIを導入、3) `qc-meteo auth login --token "qc_live_YOUR_TOKEN"` でTokenを設定する。Remote MCPを使う場合は、クライアント設定に `https://meteo.weishenai.cn/api/mcp` と認証ヘッダーを指定する。手順の実行確認はしていない。

## 変更履歴

- 2026-12-21: 初回登録

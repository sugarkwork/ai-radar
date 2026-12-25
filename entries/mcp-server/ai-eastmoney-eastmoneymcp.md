---
name: "EastmoneyMCP · 东方财富妙想 MCP"
genre: "mcp-server"
url: "https://github.com/ai-eastmoney/EastmoneyMCP"
flags: ["unverified"]
risk_notes: "READMEでは利用料金、無料枠の期間・上限、データ権限の詳細を確認できない。投稿の無料提供に関する主張は未確認。リポジトリ内容の著作権は东方财富に帰属し、許諾範囲を超える商用利用・再配布等には事前許可が必要。 GitHub APIでライセンスを確認できていません。"
repo: "ai-eastmoney/EastmoneyMCP"
stars: 25
forks: 1
open_issues: 0
size_kb: 491
language: "unknown"
created: "2026-10-31"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 8
commits_90d: 19
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/linlin454136/status/2133520906953855162"]
fetched_at: "2026-12-25T07:09:10.086675+00:00"
---

# EastmoneyMCP · 东方财富妙想 MCP

## 出来ること

- READMEによると、A株・香港株・米国株、基金、債券、指数・板块、マクロ・産業データの照会、条件による銘柄筛選、ニュース・研究レポート・公告の検索をMCP経由で利用できる。実際の取得範囲はサービス権限、銘柄のカバレッジ、更新時点に依存する。

## 目的・背景

- AIエージェントが自然言語で金融データや財経資料を照会するための接続ガイド。リポジトリは説明・接入資料であり、実際のMCPサービスはリモートにある。投資判断前にはデータ時点、出典、計算口径の確認が必要とREADMEは説明している。

## 依存関係

- Streamable HTTP対応のMCPクライアント、API Key、リモートサービスへのネットワーク接続を使用する。研究Skillsの一部では別途MQL MCP、Choice SDK、文書生成環境が必要。

## 実行条件

- サービス名はmx-ds-mcp。接続先はhttps://mxapi.eastmoney.com/mxds/mcp、認証ヘッダーはem_api_key。READMEはClaude Code、WorkBuddy、Codex、OpenClaw、Cursor、Hermes Agent、Trae、QClaw向けの公式設定文書を案内している。クライアントによって再読み込み、再起動、接続の信頼操作が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 妙想Skills公式サイトにログインし、鍵アイコンからAPI Keyを取得する。クライアントの公式設定文書に従い、接続先と認証ヘッダーを設定する。対応クライアントではEM_API_KEYの環境変数参照を利用し、鍵をログや会話に出さない。必要に応じて再読み込み後、mx_ashare_finance_dataに対象・指標・期間を含むqueryを渡し、応答のdataとmessageを確認する。

## 変更履歴

- 2026-12-25: 初回登録

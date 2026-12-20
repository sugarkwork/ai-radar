---
name: "AG-UI"
genre: "agent-framework"
url: "https://github.com/ag-ui-protocol/ag-ui"
repo: "ag-ui-protocol/ag-ui"
license: "MIT"
stars: 23138
language: "TypeScript"
created: "2025-05-07"
updated: "2026-12-20"
forks: 2053
open_issues: 744
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 102135
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/GitTrend0x/status/2122125019241230486"]
fetched_at: "2026-12-20T05:13:07.242203+00:00"
---

# AG-UI

## 出来ること

- 公式READMEでは、AG-UIをAIエージェントとユーザー向けアプリ間の接続を標準化する、軽量なイベントベースのプロトコルと説明している。エージェントから型付きイベントをストリームし、クライアント側で表示する仕組みで、Web、モバイル、ターミナル、Slackなどのアプリを接続できるとしている。MCPはツール、A2Aはエージェント間連携、AG-UIはエージェントとユーザー間の連携を担うという位置づけもREADMEに記載されている。

## 目的・背景

- READMEによると、エージェントはトークンのストリーミング、応答中のツール呼び出し、共有状態の更新、人間の確認待ち、サブエージェントの起動などを行うため、単純なリクエスト・レスポンス方式では扱いにくい。フレームワークごとの個別接続処理を、双方向イベントストリームで標準化することを目的としている。

## 依存関係

- READMEの新規アプリ手順では `npx create-ag-ui-app@latest` を実行する。生成テンプレートはOpenAIを呼び出すため、開発サーバー起動前に `OPENAI_API_KEY` を設定するよう案内されている。READMEはPythonの直接実装例について `ag-ui-protocol`、`fastapi`、`uvicorn` のインストールを示し、TypeScriptクライアント例では `@ag-ui/client` と `tsx` をインストールしている。

## 実行条件

- READMEの新規アプリ手順はCLI実行後に表示される次の手順に従う形式。README内の直接実装例ではPythonサーバーにPython 3.9以上、TypeScriptクライアントにNode.js 20以上が必要とされている。生成テンプレートの開発サーバー実行にはOpenAI APIキーが必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `npx create-ag-ui-app@latest` を実行し、表示される次の手順に従う。生成テンプレートはOpenAIを呼び出すため、開発サーバーを起動する前に `OPENAI_API_KEY` を設定する。READMEには別途、Python 3.9以上のFastAPIサーバーとNode.js 20以上のTypeScriptクライアントを使う直接実装例も掲載されている。

## 変更履歴

- 2026-12-20: 初回登録

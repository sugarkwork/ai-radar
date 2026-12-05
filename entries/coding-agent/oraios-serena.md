---
name: "Serena"
genre: "coding-agent"
url: "https://github.com/oraios/serena"
repo: "oraios/serena"
license: "unknown"
stars: 31655
language: "Python"
created: "2025-03-23"
updated: "2026-11-23"
forks: 2159
open_issues: 151
commits_30d: 74
commit_cadence: "daily"
commits_90d: 100
size_kb: 13660
archived: false
flags: ["unverified"]
risk_notes: "READMEは言語サーバー方式で40超のプログラミング言語をサポートすると記載していますが、利用者が入力・出力する自然言語への対応範囲は確認できません。JetBrainsプラグインは有料（無料試用あり）と記載されています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Shoumya23/status/2124713192081494242"]
fetched_at: "2026-11-24T06:27:53.629419+00:00"
---

# Serena

> 出典の確認日時: 2026-11-24 06:27 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- SerenaはMCP経由でAIクライアントに接続し、シンボル検索、ファイル内のシンボル一覧、参照検索、診断、編集、リファクタリングなどのツールを提供するとREADMEに記載されています。言語サーバー方式では外部依存関係の宣言検索は一般に動作せず、実装検索は言語サーバーの機能により一部言語で制限されます。JetBrainsプラグイン方式では依存関係検索や型階層なども対応すると説明されています。

## 目的・背景

- コーディングエージェントがコードのシンボルや関係を利用して、IDEに近い検索・編集機能を使えるようにするツールです。実際の作業とツール利用の調整にはLLMが必要とREADMEに明記されています。READMEにある速度・効率・信頼性や評価結果はプロジェクト側の説明であり、独立した実測としては確認していません。

## 依存関係

- MCP対応AIクライアントと、シンボル解析に使う言語サーバー、または有料のSerena JetBrainsプラグインが必要とREADMEに記載されています。言語サーバー方式の基盤は通常オープンソースまたは無償で利用可能と説明されています。

## 実行条件

- MCPサーバーをクライアントから起動する方法、またはSerena MCPサーバーをHTTPモードで起動してURLをクライアントに渡す方法がREADMEに示されています。自然言語の入出力対応範囲はREADMEから確認できません。

対応言語: 言語サーバー方式はREADME記載の40超のプログラミング言語に対応。これはコード解析対象のプログラミング言語であり、自然言語の入出力対応を示すものではない。JetBrainsプラグイン方式はJetBrains IDEがサポートする言語・フレームワークに対応すると説明。（出典: https://github.com/oraios/serena）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、対応クライアントにSerena MCPサーバーの起動コマンドを設定するか、HTTPモードのサーバーURLを登録します。利用するプロジェクトと言語に応じて言語サーバー方式またはJetBrainsプラグイン方式を選びます。

## 変更履歴

- 2026-12-05: 初回登録

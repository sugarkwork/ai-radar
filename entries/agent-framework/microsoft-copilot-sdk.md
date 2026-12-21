---
name: "Microsoft Copilot SDK"
genre: "agent-framework"
url: "https://github.com/microsoft/copilot-sdk"
repo: "microsoft/copilot-sdk"
license: "MIT"
stars: 10800
language: "Java"
created: "2026-01-14"
updated: "2026-12-21"
forks: 1563
open_issues: 187
commits_30d: 63
commit_cadence: "daily"
commits_90d: 100
size_kb: 92801
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるv1.0.32の個別機能・拡張は、添付READMEでは確認できていない。READMEに記載されたSDK全体の説明として掲載し、個別リリース内容の裏付けとは扱わない。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/GHCopilotLog/status/2121022771593458133"]
fetched_at: "2026-12-21T03:29:31.727647+00:00"
---

# Microsoft Copilot SDK

## 出来ること

- アプリにCopilotのエージェントワークフローを組み込むためのSDK。READMEは、計画、ツール呼び出し、ファイル編集などを扱うエージェントランタイムをプログラムから利用できると説明している。

## 目的・背景

- Copilot CLIのエンジンと同じランタイムをアプリから利用し、独自のオーケストレーションを構築せずにエージェント動作を組み込むことを目的としている。

## 依存関係

- 言語別SDKの実行方法により異なる。Node.jsと.NETはプラットフォームランタイム成果物を含み、Pythonはそれをダウンロードし、Rustは既定機能で同梱する。Goはバンドラー実行または互換ランタイムパッケージが必要で、Javaはプラットフォームランタイムclassifierの追加が必要。

## 実行条件

- SDKはprotocol-4 JSON-RPCでCopilotランタイムを利用する。v2は既定でネイティブRustランタイムをC ABI経由でアプリ内に読み込む。別プロセスでの起動や、TCP接続する独立ランタイムサーバーも選べる。言語別の導入手順は各SDK READMEを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 使用する言語のSDKをREADME記載のコマンドで導入し、その言語別READMEの使用例とAPI説明に従う。Node.js/TypeScriptは `npm install @microsoft/copilot-sdk`、Pythonは `pip install microsoft-copilot-sdk`、Goは `go get github.com/microsoft/copilot-sdk/go/v2`、.NETは `dotnet add package Microsoft.Copilot.SDK`、Rustは `cargo add copilot-sdk`。Javaは `com.microsoft:copilot-sdk` をMavenまたはGradleで追加する。

## 変更履歴

- 2026-12-21: 初回登録

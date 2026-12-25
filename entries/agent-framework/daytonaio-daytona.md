---
name: "Daytona"
genre: "agent-framework"
url: "https://github.com/daytonaio/daytona"
repo: "daytonaio/daytona"
license: "unknown"
stars: 71060
language: "unknown"
created: "2024-02-06"
updated: "2026-07-24"
forks: 5622
open_issues: 456
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 159744
archived: true
flags: ["unverified"]
risk_notes: "READMEによると、この公開リポジトリは2026年6月以降保守されず、サポートや保証もない。ライセンス名・具体的な利用条件は添付READMEだけでは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136431181214175411"]
fetched_at: "2026-12-25T23:25:02.737130+00:00"
---

# Daytona

## 出来ること

- AI生成コードの実行やエージェントのワークフロー向けに、分離されたサンドボックス環境を提供する。READMEでは、サンドボックスのライフサイクル管理、ファイル操作、プロセス・コード実行、実行環境設定、スナップショット、Computer Use、MCPサーバーなどを挙げている。

## 目的・背景

- エージェントや開発者がコードを実行し、ファイルやプロセスを操作できる環境を提供する基盤。READMEは、各サンドボックスに専用カーネル、ファイルシステム、ネットワークスタック、割り当てられたCPU・メモリ・ディスクがあると説明している。

## 依存関係

- READMEではOCI/Docker互換性を説明している。利用時に必要な外部サービスや具体的な依存バージョンは、添付READMEの範囲では確認できない。

## 実行条件

- Python、TypeScript、JavaScriptのコードを実行できるとREADMEに記載。アプリケーションからはSDK、API、CLIで操作する。Python SDKはpip、TypeScript SDKはnpm、Ruby SDKはgem、Go SDKはgo getによる導入例が掲載されている。必要なOS、最低バージョン、サービス構成の詳細は添付READMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のSDK導入例：Pythonは `pip install daytona`、TypeScriptは `npm install @daytona/sdk`、Rubyは `gem install daytona`、Goは `go get github.com/daytonaio/daytona/libs/sdk-go`。導入後の認証・起動手順は添付READMEの範囲では確認できない。

## 変更履歴

- 2026-12-25: 初回登録

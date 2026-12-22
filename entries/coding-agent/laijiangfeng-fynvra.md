---
name: "Fynvra"
genre: "coding-agent"
url: "https://github.com/LAIJiangFeng/fynvra"
repo: "LAIJiangFeng/fynvra"
license: "Apache-2.0"
stars: 22
language: "TypeScript"
created: "2026-10-24"
updated: "2026-12-21"
forks: 2
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 13934
archived: false
flags: ["unverified"]
risk_notes: "APIキーやMCP環境変数などの認証情報は、暗号化保管庫ではなくローカル設定ファイルに平文で保存されるとREADMEに記載。モデル利用には利用者が互換サービス、APIキー、利用枠を用意する必要がある。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122223179514961943"]
fetched_at: "2026-12-21T17:11:01.847064+00:00"
---

# Fynvra

## 出来ること

- ローカルのデスクトップでAIとの会話、コード編集、ターミナル、複数エージェントの作業をまとめて扱う。Orchestratorがタスクを分け、Workerを個別のGitブランチとworktreeで並列実行し、変更差分の確認、修正依頼、レビュー、マージを行える。役割ごとにプロンプト、モデル、推論レベル、ツール方針、承認、Skills、MCPサーバー、指示ファイルを設定できる。

## 目的・背景

- AIエージェントの作業をデスクトップ上で並行して進め、出力と変更差分を確認しながらレビュー・統合するための作業環境。READMEは、完了タスクの差分がworktree整理後も参照できるとしている。

## 依存関係

- 開発・ソース実行にはNode.js 22.19.0以上（Node.js 22推奨）、pnpm 10.26.2、Gitが必要。WindowsではGit for WindowsとGit Bashを推奨。モデルサービス、APIキー、利用可能な利用枠は利用者が用意する。

## 実行条件

- Windows x64およびmacOS（Intel / Apple Silicon）向けの配布形式がREADMEに記載されている。LinuxはAppImageのビルド設定のみで、自動リリースや更新サポートには含まれない。Git worktreeを使うには、少なくとも1コミットのあるGitリポジトリとGitのユーザー名・メール設定が必要。通常フォルダーでも利用できるが、Workerは同じディレクトリを共有し、worktree分離とGitマージは使えないため、一度に1 Workerの実行が案内されている。

対応言語: デスクトップUIは英語と中国語に対応。モデルを介した会話・コード生成の自然言語対応範囲は、READMEでは特定されていない。（出典: https://github.com/LAIJiangFeng/fynvra）
日本語対応: UIの対応言語として日本語はREADMEに記載されていない。モデルを介する機能の日本語対応はREADMEから確認できない。（出典: https://github.com/LAIJiangFeng/fynvra）

## 最短手順

- 配布版はGitHub ReleasesのAssetsから取得する。ソースから起動する場合は、`npm install --global pnpm@10.26.2`、`git clone https://github.com/LAIJiangFeng/fynvra.git`、`cd fynvra`、`pnpm install --frozen-lockfile`、`pnpm dev`の順に実行する。起動後、Settings → Model Providersで互換サービスのエンドポイント、APIキー、モデルを設定（またはローカル設定をインポート）し、役割を設定してGitリポジトリを開く。セッションでOrchestratorとモデルを選び、目標を伝えて作業を開始し、タスク・変更パネルでWorkerの出力と差分を確認する。初回の依存関係とElectronの取得にはネットワーク接続が必要。

## 変更履歴

- 2026-12-22: 初回登録

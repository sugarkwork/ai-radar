---
name: "Alibaba Cloud AutoWonder"
genre: "agent-framework"
url: "https://github.com/aliyun/alibabacloud-autowonder"
repo: "aliyun/alibabacloud-autowonder"
stars: 396
forks: 74
open_issues: 53
size_kb: 22994
language: "Java"
created: "2026-11-17"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 23
commits_90d: 23
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2134923335930651097"]
fetched_at: "2026-12-21T09:11:41.078322+00:00"
---

# Alibaba Cloud AutoWonder

## 出来ること

- 人と複数のAIエージェントが定義済みワークフローを通じてソフトウェア提供に協働する。作業項目画面、DingTalk、Feishu、AutoWonder MCP経由の個人Agentクライアントを利用できるとREADMEは説明する。Managed Runtimeは1.5.0からQoder Cloud Agents（QCA）をサポートし、1.5.1ではCommunity画面から接続を設定できる。

## 目的・背景

- Alibaba Cloudの社内AI開発実践を基に、タスクと複数のエージェントによる開発工程の連携を目的とする。READMEによれば、QCAはタスクごとにクラウドエージェント、環境、セッションを割り当て、終了時に解放する。処理容量は設定した同時実行数まで需要に応じて拡張される。自社設備またはクラウドVPCへの配備を案内している。

## 依存関係

- ローカル配備にはDocker Composeを使用する。READMEの確認手順にはMySQL、Redis、ローカルRustFSが含まれる。QCA接続にはサービス、アクセストークン、モデル、同時実行数の設定が必要。

## 実行条件

- QCAトークンの入力にはWeb Crypto対応ブラウザーとHTTPSまたはlocalhostが必要。推奨構成は複数ゾーンのアプリケーションノード2台とプライベートなデータサービス。READMEは開発・テスト・レビュー等にQwen4-Maxを推奨し、実行基盤に応じた同等のモデル名を使うよう案内する。Communityの独自コードと文書はMIT、第三者コンポーネントは各ライセンスに従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEではリポジトリをcloneし、ルートのlocal-deploy-quickstart.mdに従って専用Composeプロジェクトと空きポートで起動する。AutoWonder、MySQL、Redis、RustFSの正常性を確認し、添付ファイルのアップロード、プレビュー、ダウンロード後に元ファイルと内容を照合する。QCAを使う場合はオンラインのRuntimeインスタンスを開き、Create execution agentからQoder Cloud Agentを選び、サービス、トークン、モデル、同時実行数を設定する。

## 変更履歴

- 2026-12-22: 初回登録

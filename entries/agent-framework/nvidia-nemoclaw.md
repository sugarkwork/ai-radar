---
name: "NVIDIA NemoClaw"
genre: "agent-framework"
url: "https://github.com/NVIDIA/NemoClaw"
repo: "NVIDIA/NemoClaw"
license: "Apache-2.0"
stars: 23246
language: "Rust"
created: "2026-03-15"
updated: "2026-12-21"
forks: 3266
open_issues: 302
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 463193
archived: false
flags: ["unverified"]
risk_notes: "READMEは対応状況がエージェント、イメージ、モデル、プラットフォームに依存するとしている。選択する構成の現行制限を確認する必要がある。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/GitTrend0x/status/2134861556026343537"]
fetched_at: "2026-12-21T05:45:32.709917+00:00"
---

# NVIDIA NemoClaw

## 出来ること

- 公式READMEによると、YAMLファイルでエージェント、モデル、ツール、ネットワークアクセスを設定し、CLIまたはRust SDKでサンドボックス化されたAIエージェントの構成をプレビュー・適用できる。OpenClawまたはHermesをNVIDIA OpenShellサンドボックスで実行し、ホスト型エンドポイントまたは管理対象のvLLM、Ollama、llama.cppサービスに接続できる。スキルフォルダーやMCPサーバーの追加、ネットワークポリシーとAPI認証情報の設定、サンドボックス交換後も残すファイルのマウントにも対応すると記載されている。サポートはエージェント、イメージ、モデル、プラットフォームに依存する。

## 目的・背景

- READMEは、個別のライフサイクルコマンドに代わるdesired-state方式としてAgent Configsを説明している。単一のYAMLでデプロイを記述し、nemoclaw planで変更を確認してからnemoclaw applyで反映する。投稿者はNemoClawをNVIDIA OpenShellの隔離サンドボックスでエージェントを運用する環境と紹介しているが、投稿中の評価的な表現は投稿者の説明であり、独立測定ではない。

## 依存関係

- READMEでは、実行対象にOpenClawまたはHermes、NVIDIA OpenShellサンドボックスを挙げ、モデル接続先としてホスト型エンドポイント、管理対象vLLM、Ollama、llama.cppを案内している。具体的な依存バージョンはREADME本文に示されていない。

## 実行条件

- README記載の配布条件は、v0.1.0 CLIのインストールと初回デプロイチュートリアルの実施。v0.1.0以降のリリースにはLinuxおよびApple silicon macOS向けのワンコマンドインストーラーが添付され、オンボーディングを開始するとある。Windows ARM64にはネイティブバンドルがなく、WSL2でソースからオンボーディングする案内がある。実際の対応可否は選択したエージェント、イメージ、モデル、プラットフォームと現行制限に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、公式インストール手順からv0.1.0 CLIを導入し、初回デプロイチュートリアルを進める。YAMLでデプロイ内容を定義し、nemoclaw planで変更をプレビューしてからnemoclaw applyで適用する。チュートリアルではOpenClawの応答確認を案内している。これはREADMEに記載された手順であり、今回独立に実行・検証したものではない。

## 変更履歴

- 2026-12-21: 初回登録

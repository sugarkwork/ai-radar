---
name: "AgentKey"
genre: "mcp-server"
url: "https://github.com/chainbase-labs/Agentkey"
repo: "chainbase-labs/Agentkey"
license: "Apache-2.0"
stars: 695
language: "Shell"
created: "2026-04-23"
updated: "2026-12-11"
forks: 81
open_issues: 7
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 452
archived: false
flags: ["unverified"]
risk_notes: "READMEは単一のサブスクリプションで複数サービスを利用できると説明するが、料金、サービス別の利用上限、利用可能なプラットフォームの最新一覧はこの資料だけでは確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2133785326095138848"]
fetched_at: "2026-12-24T11:33:15.313614+00:00"
---

# AgentKey

## 出来ること

- 公式READMEは、AIエージェントからWebページの内容抽出、Twitter/X・LinkedIn・RedditなどのSNS情報、YouTube・Bilibili動画の字幕や内容、GitHubリポジトリ情報などを扱う機能を説明している。これらはREADMEに記載された機能説明であり、個々のサービスでの可用性や結果の品質を独立に確認したものではない。

## 目的・背景

- READMEによると、外部サービスごとにAPIキーや契約、呼び出し方法を管理する手間を減らし、AgentKey経由で外部データアクセスをまとめることを目的としている。READMEは単一のサブスクリプションを案内しているが、料金やサービス別の利用条件はこの資料からは確認できない。

## 依存関係

- READMEに記載されたDeepSeek Harness連携では、Loaderのmoduleに `@deepseek-ai/dsh-mcp-client` を指定し、MCPの `serverName` は `agentkey`。CLIによる導入では `npx` を使用する。

## 実行条件

- READMEはmacOS/Linux向けに `curl -fsSL https://agentkey.app/install.sh | bash`、Windows向けにPowerShellで `irm https://agentkey.app/install.ps1 | iex` を案内している。DeepSeek Harnessでは認証にdevice-code方式を使い、CLIがローカルのホームパッチにBearerキーを保存すると説明している。既存環境での実行確認は行われていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、macOS/LinuxまたはWindows用のワンラインインストーラーを実行し、ブラウザーでログインした後、エージェントを再起動する。DeepSeek Harnessのみを手動導入する場合は、README記載の `npx -y skills add chainbase-labs/agentkey -g -a universal -s agentkey -y` と `npx -y @agentkey/cli --auth-login --only dsh` を順に実行する。導入確認ではMCPのコアツールが見えることを確認し、実際の検索では `find_tools`、`describe_tool`、`execute_tool` の呼び出しまで確認するよう説明されている。

## 変更履歴

- 2026-12-24: 初回登録

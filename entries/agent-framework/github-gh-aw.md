---
name: "GitHub Agentic Workflows (gh-aw)"
genre: "agent-framework"
url: "https://github.com/github/gh-aw"
repo: "github/gh-aw"
license: "MIT"
stars: 5910
language: "Go"
created: "2025-08-12"
updated: "2026-12-27"
forks: 693
open_issues: 543
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 4285274
archived: false
flags: ["unverified"]
risk_notes: "READMEは、権限・ツール・ネットワークアクセス・生成ファイルの確認と人間による監督が必要で、問題が起こり得ると注意している。また、バージョン0.83.3以上0.85.4未満に脆弱性が見つかり、該当リリースは予防措置として撤回されたと記載。投稿にある「6層」や「API Keyに触れない」などの詳細は、添付READMEの記述だけでは個別に確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TiagerBao/status/2137035372781879364"]
fetched_at: "2026-12-27T20:22:06.114631+00:00"
---

# GitHub Agentic Workflows (gh-aw)

## 出来ること

- Markdown本文にエージェントへのタスクを書き、YAML frontmatterでトリガー、権限、ツール、AIエンジンを設定して、GitHub Actions上でリポジトリ作業を自動化する。READMEが用途例として挙げるのはIssueトリアージ、PRレビュー、CI失敗調査、ドキュメント保守、依存関係分析、リポジトリレポート。組み込みエンジンはGitHub Copilot、Claude Code、OpenAI Codex、Google Gemini、Pi。

## 目的・背景

- 推論や解釈を必要とするリポジトリ作業にAIワークフローを加える。ビルド、テスト、lint、デプロイ、再現可能なスクリプトには従来のGitHub Actionsを使い、gh-awは既存CI/CDを補完するものとREADMEは説明している。

## 依存関係

- GitHub CLI拡張としてインストールする。READMEのインストール例は `gh extension install github/gh-aw`。生成したワークフローの実行にはGitHub Actionsを使い、クイックスタートではAIエンジンの選択と認証を案内している。

## 実行条件

- ワークフロー定義を `gh aw compile` で検証・コンパイルし、標準のGitHub Actions workflowである `.lock.yml` を生成して実行する。READMEによればエージェントジョブは既定で読み取り専用かつサンドボックス化され、設定した書き込みは通常、検証後に別ジョブのsafe-outputsで適用される。これらの制御は設定可能であり、権限、ツール、ネットワークアクセス、生成ファイルの確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub CLI拡張を `gh extension install github/gh-aw` でインストールする。READMEが案内するクイックスタートに従ってAIエンジンを選び、サンプルワークフローを追加してGitHub Actionsで実行する。独自ワークフローではYAML frontmatterにトリガー等を設定し、Markdown本文にタスクを書く。

## 変更履歴

- 2026-12-27: 初回登録

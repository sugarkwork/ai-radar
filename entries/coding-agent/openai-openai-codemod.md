---
name: "CodeMod"
genre: "coding-agent"
url: "https://github.com/openai/openai-codemod"
repo: "openai/openai-codemod"
license: "Apache-2.0"
stars: 129
language: "JavaScript"
created: "2026-10-26"
updated: "2026-12-22"
forks: 16
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 18
size_kb: 356
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、0.2リリース系列では旧アプリケーションのSQLiteプロジェクトをこの実装で再開できず、自動変換もない。旧版からの移行条件はアップグレードガイドの確認が必要。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2132338067264380980"]
fetched_at: "2026-12-26T22:20:27.632824+00:00"
---

# CodeMod

## 出来ること

- Codexを使い、GitHub Issues、Linear、Jira Cloud、ChatGPT Space、またはGit管理の記録を使って、別技術への移行を計画・実行する。READMEでは、レビュー済みのソース挙動、移行先テスト、合意した契約に対する独立検証を含む段階的な変換ワークフローを説明している。アップグレードとアーキテクチャ再構築のワークフローは未対応と記載されている。

## 目的・背景

- 移行の意図、挙動カタログ、移行ブリーフ、合意済みの結果や制約の変更には人間の承認を求める。移行先の検証は、承認済み要件のうちテストした範囲を確認するもので、移行元と移行先の同等性を立証するものではない。

## 依存関係

- Codexと、HTTPSまたはSSHのリモートおよびコミット済みベースラインを持つGitソースが必要。記録先ごとにアクセス要件があり、GitHub Issuesでは選択した記録リポジトリへのアクセス、LinearとJiraでは接続済み連携と移行先アクセスが必要。Git管理の記録では書き込み可能な移行リポジトリと設定済みのコミットIDが必要。

## 実行条件

- READMEはCodeModをskills-only pluginと説明し、同梱MCPサーバー、ローカルのワークフローデータベース、アプリケーションダッシュボードはないとしている。Cloudタスクでは選択環境に公開済みプラグインが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入手順は、管理マーケットプレイスで利用できる場合はcodemodを導入する方法、または配布ZIPを用意して展開し、親ディレクトリから `codex plugin marketplace add ./openai-codemod` と `codex plugin add codemod@openai-codemod` を実行してCodexを再起動する方法。開始時は対象リポジトリをCodexで開き、`@codemod help me start a migration for this repository` と依頼する。

## 変更履歴

- 2026-12-26: 初回登録

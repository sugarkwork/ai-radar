---
name: "Claude Code Action"
genre: "coding-agent"
url: "https://github.com/anthropics/claude-code-action"
repo: "anthropics/claude-code-action"
license: "MIT"
stars: 10045
language: "TypeScript"
created: "2025-05-19"
updated: "2026-11-21"
forks: 2292
open_issues: 971
commits_30d: 47
commit_cadence: "daily"
commits_90d: 100
size_kb: 3585
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/h0russs/status/2119458812641886281"]
fetched_at: "2026-11-22T13:39:08.386327+00:00"
---

# Claude Code Action

> 出典の確認日時: 2026-11-22 13:38 UTC ～ 2026-11-22 13:39 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、GitHub PRやissueでコード、アーキテクチャ、プログラミングについて質問でき、PR変更のレビューや、修正・リファクタリング・機能追加を行う。コメントやPRレビューとの連携、GitHub API・ファイル操作ツール、構造化JSON出力にも対応すると説明されている。これらは配布元が記載する機能で、独立した動作確認ではない。

## 目的・背景

- GitHub上のPR・issue対応やリポジトリ作業をClaude Codeで支援・自動化するGitHub Action。workflowの文脈に応じて実行モードを選択するとREADMEに記載されている。

## 依存関係

- GitHub ActionsとClaude Codeを利用する。READMEはAnthropic API（API keyまたはworkload identity federation）、Amazon Bedrock、Google Vertex AI、Microsoft Foundryを認証・接続先として挙げている。

## 実行条件

- 処理は利用者自身のGitHub runner上で実行され、Anthropic API呼び出しは選択したプロバイダーに送られるとREADMEに記載。GitHub Appのquickstartではリポジトリ管理者権限が必要で、README記載の`/install-github-app`による手順はAnthropic API直接利用者向け。Bedrock、Vertex AI、Microsoft Foundryは別のクラウドプロバイダー手順を参照する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのquickstartでは、ターミナルでClaude Codeを開き、`/install-github-app`を実行してGitHub Appと必要なsecretsを設定する。手動設定や他の認証方式はSetup GuideおよびCloud Providersの案内を参照。

## 変更履歴

- 2026-12-05: 初回登録

---
name: "Belph"
genre: "coding-agent"
url: "https://github.com/maito1201/belph"
repo: "maito1201/belph"
license: "unknown"
stars: 4
language: "Rust"
created: "2026-12-21"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 6546
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、リポジトリのライセンス情報もunknown。利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136795410962534557"]
fetched_at: "2026-12-26T22:01:58.216986+00:00"
---

# Belph

## 出来ること

- GitHubの変更から仕事をチケット化し、選択したエージェントに進めさせる。チケットには段階と受け入れ要件を設定でき、実行役は項目ごとの確認内容と根拠を報告してから次の段階へ進む。PRは別のレビュアーが項目ごとに確認し、修正が必要なら修正チケットを作成して再確認する。オートメーション図で収集・整理・遂行の流れや条件を設定できる。

## 目的・背景

- AIエージェントに仕事を任せた後の見守りを引き受け、承認が必要な操作やAIでは確認できない判断を人に回す個人用デスクトップアプリとして説明されている。

## 依存関係

- 利用するCLIとしてClaude Code、Codex、OpenCodeのいずれか、GitHub CLI（gh）、Node.js、pnpm、Rustが必要。CLIはPATH設定、認証、モデル設定を済ませ、GitHub CLIはログインしておく。

## 実行条件

- READMEではmacOS向けの個人用MVPと説明されている。Windowsでもビルドと起動はできるが、Claude Desktopの会話へ指示を送る機能は動作しない。初回起動時にエージェントの応答確認と初期設定を行う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 必要なCLIとGitHub CLIをインストールして認証・設定し、Node.js、pnpm、Rustを用意する。リポジトリで `pnpm install`、続けて `pnpm tauri dev` を実行する。初期設定後、ボード右側のアシスタントにチケットの進行を依頼できる。

## 変更履歴

- 2026-12-26: 初回登録

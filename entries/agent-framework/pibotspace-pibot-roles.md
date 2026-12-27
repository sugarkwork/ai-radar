---
name: "Pi Bot Roles"
genre: "agent-framework"
url: "https://github.com/pibotspace/pibot-roles"
repo: "pibotspace/pibot-roles"
license: "Apache-2.0"
stars: 65
language: "TypeScript"
created: "2026-11-19"
updated: "2026-12-16"
forks: 6
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 7
size_kb: 391
archived: false
flags: ["unverified"]
risk_notes: "候補投稿の主な説明対象はPi Bot本体だが、このリポジトリが配布するのは公式の役割とグループテンプレート。Pi Bot本体の機能・対応OS・プライバシーや権限動作は、このREADMEでは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/tetumemo/status/2124503427212611691"]
fetched_at: "2026-12-27T03:09:55.256077+00:00"
---

# Pi Bot Roles

## 出来ること

- Pi Botで使うBot役割とグループテンプレートを提供する。役割パッケージにはBotの名前、ペルソナ、作業規範、権限、クイックプロンプト、スキルが含まれる。グループテンプレートにはメンバー、コーディネーター、告知設定、各Botとそのスキルが含まれる。

## 目的・背景

- Pi Botで使う公式の役割とグループテンプレートをまとめたリポジトリ。READMEによると、全ユーザー向けテキストは中国語と英語で用意されている。

## 依存関係

- テンプレートの利用にはPi Botを使う。リポジトリへの変更チェックはNode.js 22で実行でき、追加依存関係は不要とREADMEに記載されている。

## 実行条件

- テンプレートはPi Botのアプリに追加して利用する。READMEでは、公式ライブラリから開く方法と、GitHub Releasesの.pibotファイルをアプリへドラッグする方法を案内している。開発時のチェックにはNode.js 22が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. roles.pibot.spaceで役割またはグループを選び「Open in Pi Bot」を使う。アプリが公式ライブラリから取得して署名を検証し、追加前に確認を求める。2. またはGitHub Releasesから.pibotファイルを取得し、Pi Botへドラッグする。公式リリースのパッケージはverifiedとして表示され、その他のパッケージはunverifiedとして権限とスキルを確認できる。

## 変更履歴

- 2026-12-27: 初回登録

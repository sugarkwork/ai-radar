---
name: "Google Design.md"
genre: "coding-agent"
url: "https://github.com/google-labs-code/design.md"
repo: "google-labs-code/design.md"
license: "Apache-2.0"
stars: 29224
language: "TypeScript"
created: "2026-04-10"
updated: "2026-11-18"
forks: 2363
open_issues: 50
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 9
size_kb: 399
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/eng_khairallah1/status/2120247809018622015"]
fetched_at: "2026-11-30T10:38:41.893108+00:00"
---

# Google Design.md

## 出来ること

- DESIGN.mdは、コーディングエージェントにビジュアルアイデンティティを伝えるため、機械可読なYAMLデザイントークンと、人が読めるデザインの背景・適用理由をMarkdownでまとめる形式。READMEによると、CLIで仕様に沿った検証、トークン参照の誤りの検出、WCAGコントラスト比の確認、構造上の指摘のJSON出力ができる。また、2つのファイル間でトークンと文章の差分を確認できる。これらはREADMEに記載された機能であり、ここでは独立に実行確認していない。

## 目的・背景

- デザインシステムの値と、それらをどう適用するかの理由を、エージェントが参照できる永続的で構造化された形で渡す仕様。

## 依存関係

- READMEにはnpmパッケージ「@google/design.md」のインストールまたはnpxでの実行方法が記載されている。

## 実行条件

- npm経由でCLIを利用する。コマンドはファイルパスまたは標準入力「-」を受け付け、出力形式は既定でJSON。Windows/PowerShellで直接「npx @google/design.md lint DESIGN.md」が出力しない、またはMarkdownエディターを開く場合は、READMEは「npx -p @google/design.md designmd lint DESIGN.md」を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmパッケージをインストールする場合は「npm install @google/design.md」。検証は「npx -p @google/design.md designmd lint DESIGN.md」、2ファイルの比較は「npx -p @google/design.md designmd diff DESIGN.md DESIGN-v2.md」。Windows/PowerShellではREADME記載のdot-free alias「designmd」を使う。

## 変更履歴

- 2026-12-04: 初回登録

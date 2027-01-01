---
name: "@cloudflare/oxlint-config"
genre: "other"
url: "https://github.com/cloudflare/oxlint-config"
repo: "cloudflare/oxlint-config"
license: "Apache-2.0"
stars: 623
language: "JavaScript"
created: "2026-11-19"
updated: "2026-12-30"
forks: 11
open_issues: 5
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 17
size_kb: 116
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Ryrenz/status/2126255984054083662"]
fetched_at: "2027-01-01T09:11:12.840918+00:00"
---

# @cloudflare/oxlint-config

## 出来ること

- JavaScriptとTypeScript向けのOxlint共有設定を提供する。型安全性、Promise処理、type-only importに関するルールを追加し、設定に応じてTypeScriptコンパイラのエラーもlint結果とともに報告する。

## 目的・背景

- READMEによると、[@nkzw/oxlint-config](https://github.com/nkzw-tech/oxlint-config)を基に、型安全性、Promise処理、type-only import向けルールを加えた設定。

## 依存関係

- Standalone Oxlintでは`@cloudflare/oxlint-config`、`oxlint@^1.97.0`、型認識バックエンドの`tsrs@^7.1.0`を開発依存としてインストールする。Vite+経由では`vite-plus@1.7.0`以降を使い、Oxlintと型認識バックエンドはVite+が提供する。

## 実行条件

- Node.js 22.xでは22.18以降、またはNode.js 24以降が必要。READMEはNode.js 22.18を、追加フラグなしで`oxlint.config.ts`を読み込める最初の22.xリリースとしている。Vite+経由では`vite-plus@1.7.0`以降が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Standaloneの場合はREADME記載のコマンドで設定、Oxlint、`tsrs`をインストールし、プロジェクトルートに`oxlint.config.ts`を作成する。`@cloudflare/oxlint-config`をimportして`extends`に指定し、`env`と`ignorePatterns`も設定して`oxlint .`を実行する。既存プロジェクトでは、設定を導入するコミットで新たに失敗するルールを一時的に無効化し、その後ルールごとに修正または無効化理由を整理する手順がREADMEにある。

## 変更履歴

- 2027-01-01: 初回登録

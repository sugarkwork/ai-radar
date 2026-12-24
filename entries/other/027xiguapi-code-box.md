---
name: "Code Box"
genre: "other"
url: "https://github.com/027xiguapi/code-box"
repo: "027xiguapi/code-box"
license: "GPL-3.0"
stars: 4173
forks: 293
open_issues: 16
size_kb: 3530
language: "TypeScript"
created: "2024-07-09"
updated: "2026-11-18"
archived: false
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2133800678112026654"]
fetched_at: "2026-12-24T09:14:09.511836+00:00"
---

# Code Box

## 出来ること

- READMEでは、対応サイトの記事をHTMLまたはMarkdownで保存し、コードをコピーできるブラウザー拡張として紹介されています。ログインポップアップやアプリへの誘導表示の抑制、「フォロー後に全文を読める」といった表示への対応も記載されています。記事同期機能は29以上のプラットフォームに対応すると作者が説明し、既定では下書き保存としています。

## 目的・背景

- 元投稿は、コードのコピーにログインやアプリへの移動を求められる不便を挙げ、この拡張を紹介しています。READMEは記事保存、コードコピー、ポップアップ抑制に加え、複数プラットフォームへの記事同期を用途として説明しています。

## 依存関係

- READMEのソース導入手順では、Gitとpnpmを使い、依存関係をインストールしてから開発またはビルドする方法が示されています。

## 実行条件

- READMEにはChrome、Edge、360ブラウザー、Firefoxの拡張ストアから導入する方法と、ソースをビルドしてChromeの拡張機能管理画面から読み込む方法が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースから導入する場合は、`git clone https://github.com/027xiguapi/code-box.git`、`pnpm install`、`pnpm dev`または`pnpm build`を実行します。ビルド後はChromeで`chrome://extensions`を開き、デベロッパーモードを有効にして拡張機能を読み込みます。ストアから導入する場合は各ブラウザーの拡張ストアで`codebox`を検索します。

## 変更履歴

- 2026-12-24: 初回登録

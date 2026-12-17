---
name: "Strata"
genre: "other"
url: "https://github.com/robertdevore/strata"
repo: "robertdevore/strata"
license: "MIT"
stars: 0
language: "TypeScript"
created: "2026-02-18"
updated: "2026-12-17"
forks: 0
open_issues: 2
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 13
size_kb: 2364
archived: false
flags: ["unverified"]
risk_notes: "投稿はStrataを3つのagent skillsと5つのmemory modesを備えると説明していますが、確認した公式READMEはローカル優先のMarkdownノートアプリとして紹介しており、それらの機能は確認できません。投稿の説明と実用・再現性は未確認です。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/deviorobert/status/2120506805914677453"]
fetched_at: "2026-12-17T23:23:20.062312+00:00"
---

# Strata

## 出来ること

- 公式READMEによると、Markdownノートの作成・編集、検索、関連ノートとバックリンクの表示、プロジェクト整理、フォルダからのMarkdown読み込みができます。任意の複数プロバイダー対応AIアシスタントには、読み取り専用、編集前の確認、自動適用のモードがあります。ローカルCLIとAPIで自動化できます。

## 目的・背景

- 公式READMEでは、ローカル優先のノートアプリとして説明されています。ノートと設定は、外部AIプロバイダーや連携を明示的に設定しない限りローカルSQLiteに保存されるとしています。

## 依存関係

- 公式READMEはElectron、React、TypeScript、CodeMirror、SQLiteを使用すると記載しています。ソースから実行する場合はNode.js 22以降が必要です。

## 実行条件

- 公式READMEのソース実行手順は、`npm install`の後に`npm run dev`です。デスクトップ向けにはGitHub ReleasesからDMG、NSISインストーラー、AppImageをダウンロードする方法が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースから試す場合は、Node.js 22以降の環境でリポジトリを取得し、`npm install`、`npm run dev`を実行します。投稿にあるagent skillsやmemory modesの設定手順は、確認したREADMEにはありません。

## 変更履歴

- 2026-12-17: 初回登録

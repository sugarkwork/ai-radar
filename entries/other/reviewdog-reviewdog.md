---
name: "reviewdog"
genre: "other"
url: "https://github.com/reviewdog/reviewdog"
repo: "reviewdog/reviewdog"
license: "MIT"
stars: 9838
language: "Go"
created: "2016-10-17"
updated: "2026-12-25"
forks: 522
open_issues: 136
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 7892
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136439818020077639"]
fetched_at: "2026-12-26T04:16:29.605436+00:00"
---

# reviewdog

## 出来ること

- lintツールの出力を読み取り、差分内の指摘をコードホスティングサービスへレビューコメントとして投稿できます。READMEはGitHub Checks、GitHub Pull Requestレビューコメント、GitHub Annotations、GitLab Merge Request discussions、Bitbucket Code Insights Reportsなどの出力先を列挙しています。ローカルでもlint出力を差分で絞り込めます。

## 目的・背景

- lintツールと連携してコードレビューコメントを自動投稿し、コードベースの健全性を保つためのツールとして説明されています。

## 依存関係

- READMEにはGoによるインストール方法として `go install github.com/reviewdog/reviewdog/cmd/reviewdog@latest` が記載されています。その他の依存関係は、提示されたREADME範囲から確認できません。

## 実行条件

- READMEには、Goでのインストール、curlまたはwgetを使ったインストールスクリプト、Homebrew、Scoopの手順があります。OSの網羅的な対応条件や必要バージョンは、提示されたREADME範囲から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Goが利用できる環境では `go install github.com/reviewdog/reviewdog/cmd/reviewdog@latest` でインストールできます。lint結果を標準入力から渡し、出力形式に応じた `-efm`（errorformat）などを指定します。READMEの例では `{file}:{line number}:{column number}: {message}` 形式に `%f:%l:%c: %m` を使います。

## 変更履歴

- 2026-12-26: 初回登録

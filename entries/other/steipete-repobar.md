---
name: "RepoBar"
genre: "other"
url: "https://github.com/steipete/RepoBar"
repo: "steipete/RepoBar"
stars: 2240
forks: 139
open_issues: 1
size_kb: 12135
language: "Swift"
created: "2025-11-24"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 44
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2134178100535566490"]
fetched_at: "2026-12-22T12:51:19.043385+00:00"
---

# RepoBar

## 出来ること

- READMEによると、macOSのメニューバーでGitHubリポジトリのIssue、PR、CI、リリース、API制限を確認できる。ローカルチェックアウトを設定すると、ブランチや未コミット変更も表示する。

## 目的・背景

- 複数のGitHubリポジトリを保守する際、状態確認をメニューにまとめる。CLIは自動化や診断にも利用できると説明されている。

## 依存関係

- 開発にはXcode 26、Swift 6.2、Node.js 22.13以上、pnpm 11が必要。通常利用の要件と開発要件は異なる。

## 実行条件

- macOS 15以上。GitHub.comではGitHub Appのインストール範囲とユーザー権限がアクセスを制限する。SAML SSOなどでは読み取り権限を持つPATも選択可能。GitHub EnterpriseにはHTTPSホストとOAuth設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `brew install --cask repobar` を実行する。
2. Applicationsから開き、Sign in to GitHubでブラウザ認証する。
3. Preferences → Repositoriesで表示・固定対象を選ぶ。
4. メニューからリポジトリを選択する。
5. CLIを使う場合はPreferences → Advanced → CLIから導入し、`repobar rate-limits --plain` などを実行する。

## 変更履歴

- 2026-12-22: 初回登録

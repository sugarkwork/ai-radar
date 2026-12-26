---
name: "Komi Store"
genre: "other"
url: "https://github.com/komi-store/komi-store"
repo: "komi-store/komi-store"
license: "Apache-2.0"
stars: 26895
language: "Kotlin"
created: "2025-11-21"
updated: "2026-12-19"
forks: 985
open_issues: 146
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 100
size_kb: 107726
archived: false
flags: ["unverified"]
risk_notes: "アプリが取得する第三者配布物はプロジェクト側で審査・検証・安全保証されない。macOS版は未公証とREADMEに記載。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Ryrenz/status/2123803590904971331"]
fetched_at: "2026-12-26T02:46:08.886695+00:00"
---

# Komi Store

## 出来ること

- GitHub、Codeberg、Forgejo、Gitea上の公開リリースを閲覧・発見し、リリース資産をインストールできる。インストール済みアプリの管理、ダウンロードミラー、コレクション、ローカライズなどを備えるとREADMEに記載。プロジェクトは第三者の配布物を審査・検証せず、安全性を保証しないと明記している。

## 目的・背景

- 複数のforgeに公開されたオープンソースソフトウェアの発見とインストールを簡単にする、クロスプラットフォームのアプリストアとして説明されている。

## 依存関係

- READMEにアプリ利用時の具体的な依存関係の記載は確認できない。

## 実行条件

- READMEはクロスプラットフォーム対応と説明し、GitHub Releases、F-Droid、Scoop、WinGet、Homebrewからの入手手順を掲載。macOS版は未公証で、初回起動時に警告が表示される場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の入手手順から利用環境に合う方法を選ぶ。例：Windowsでは `winget install zed.rainxch.githubstore`、macOSでは `brew tap komi-store/komi-store` の後に `brew install --cask komi-store`。第三者の配布物は配布者を確認してからインストールする。

## 変更履歴

- 2026-12-26: 初回登録

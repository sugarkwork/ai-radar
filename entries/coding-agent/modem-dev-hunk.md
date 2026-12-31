---
name: "Hunk"
genre: "coding-agent"
url: "https://github.com/modem-dev/hunk"
repo: "modem-dev/hunk"
license: "MIT"
language: "TypeScript"
created: "2026-03-17"
updated: "2026-12-30"
forks: 377
open_issues: 193
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 48830
archived: false
stars: 10116
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/hsianghui/status/2138190425353765256"]
fetched_at: "2026-12-31T07:08:33.128948+00:00"
---

# Hunk

## 出来ること

- 複数ファイルの変更をサイドバー付きのレビュー画面で確認できる。分割・統合・自動レイアウト、ファイルやGit変更の監視、自分のマシン上のブラウザでのレビュー、マウスによる行範囲コメントに対応。キーボード、マウス、ページャー、Git difftoolから利用できる。GitHubのPR・コミット・比較も `hunk gh` で開ける。READMEはインラインのAI・エージェント注釈機能も記載している。

## 目的・背景

- コード変更を対話的にレビューするターミナル差分ビューアとして説明されている。

## 依存関係

- npmで導入する場合はNode.js 22以降が必要。インストールスクリプト、Homebrew、mise、Nix経由ではNode.jsを必要としない単体バイナリが提供される。Gitは多くの利用方法で推奨。GitHubの非公開リポジトリや高いAPI上限を使う場合は `GH_TOKEN`、または未設定時の `GITHUB_TOKEN` が必要。

## 実行条件

- macOS（arm64、x64）、Linux（arm64、x64、glibc）、Windows（x64）に対応。Windowsはmise 2026.8.6以降が必要。Windows arm64およびmusl系Linux（Alpineなど）向けの事前ビルドバイナリは公開されていない。x86-64ではSSE4.2対応CPUが必要で、READMEはIntel Nehalem（2008年）以降またはAMD Bulldozer（2011年）以降を例示。GitHub Enterpriseは未対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のnpm導入例: `npm i -g hunkdiff`（Node.js 22以降）。起動してヘルプを見るには `hunk`。作業ツリーの変更を確認するには `hunk diff`、ブラウザ表示には `hunk diff --web`。

## 変更履歴

- 2026-12-31: 初回登録

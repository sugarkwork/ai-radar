---
name: "CodexBar"
genre: "other"
url: "https://github.com/steipete/CodexBar"
repo: "steipete/CodexBar"
stars: 23858
forks: 2348
open_issues: 55
size_kb: 402906
language: "Swift"
created: "2025-11-16"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/naka_1717/status/2134582081619677189"]
fetched_at: "2026-12-21T10:51:38.036577+00:00"
---

# CodexBar

## 出来ること

- 作者によると、CodexやClaudeなどのAIサービスの利用枠とリセットまでの時間を表示できる。取得元に応じてクレジット残高、支出、ローカルのコスト情報も表示する。対応する認証方法や取得可能な情報はサービスごとに異なる。実用・再現性は未確認。

## 目的・背景

- AIコーディングサービスの利用枠を確認し、長い作業を始める時期の判断に役立てる。利用上限そのものを増やす機能はREADMEで説明されていない。

## 依存関係

- Linuxデスクトップ版はQt 6.4以上、glibc 2.39以上、別途インストールしたCodexBar CLIが必要。ユーザー単位のインストーラーはPython 3を使用する。サービスの利用量取得には、対象に応じてCLI認証、OAuth、APIキー、ブラウザーセッション等を使用する。

## 実行条件

- macOSアプリはmacOS 14以上。Linuxデスクトップ版はWaylandとX11に対応し、公開アーカイブの対象はx86_64とARM64。CLIはmacOS/Linux向けに配布されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOSではGitHub Releasesからアプリを取得するか、`brew install --cask codexbar` を実行する。Settings → Providersで利用するサービスを有効化し、対象サービスの認証方法を設定する。LinuxのCLIはHomebrewで `brew install steipete/tap/codexbar`、Arch Linuxでは `yay -S codexbar-cli` とREADMEに記載されている。

## 変更履歴

- 2026-12-22: 初回登録

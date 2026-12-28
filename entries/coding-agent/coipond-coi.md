---
name: "Coi (Code on Incus)"
genre: "coding-agent"
url: "https://github.com/coipond/coi"
repo: "coipond/coi"
license: "MIT"
stars: 826
language: "Go"
created: "2026-01-07"
updated: "2026-12-28"
forks: 72
open_issues: 43
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 17602
archived: false
flags: ["unverified"]
risk_notes: "READMEではmacOS時にLima VMがホームフォルダを読み書き共有し、VM自体は追加のセキュリティ境界ではないと説明されている。ホストや認証情報へのアクセス制限、監視・検知の実効性は独立に確認していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/hsianghui/status/2137282861766242765"]
fetched_at: "2026-12-28T03:10:00.035654+00:00"
---

# Coi (Code on Incus)

## 出来ること

- Claude Code、Codex CLI、opencode、opencode2、pi、omp、gooseなどのAIコーディングツールを、root権限・systemd・Dockerを使えるIncusのLinuxシステムコンテナ内で動かす。プロジェクトをコンテナの`/workspace`にマウントし、ワークスペースの変更をホスト側へ保存する。ネットワーク制御にはopen、learn、restricted、allowlist、noneの各モードがあり、監視は初期設定では無効。READMEに記載された機能・説明であり、分離や監視の有効性を独立実測したものではない。

## 目的・背景

- AIコーディングエージェントにrootやDockerなどの操作環境を与えつつ、ホスト環境や認証情報へのアクセスを制限する用途として紹介されている。認証情報は明示的にマウントまたは転送しない限りコンテナに入らない、とREADMEは説明している。

## 依存関係

- LinuxではIncusが必要。macOSではLima VMを使い、Homebrew、macOS 13以降、約15 GBの空きディスク容量が必要とREADMEに記載されている。

## 実行条件

- READMEの基本手順は、インストールスクリプトを実行し、初回に`coi build`でベースイメージを作成してから、プロジェクトディレクトリで`coi shell`を起動する流れ。macOSでは専用のインストールスクリプトを使う。Codex CLIなど一部ツールはビルド時のオプトイン設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順：`curl -fsSL https://raw.githubusercontent.com/coipond/coi/master/install.sh | bash`、`coi build`、プロジェクトディレクトリで`coi shell`。この手順はREADMEの記載を要約したもので、実行確認はしていない。

## 変更履歴

- 2026-12-28: 初回登録

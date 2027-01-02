---
name: "walle"
genre: "coding-agent"
url: "https://github.com/sidharthrajaram/walle"
repo: "sidharthrajaram/walle"
license: "MIT"
language: "Swift"
updated: "2026-12-12"
open_issues: 5
commit_cadence: "weekly"
size_kb: 73
archived: false
stars: 660
forks: 60
created: "2026-12-01"
commits_30d: 16
commits_90d: 16
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Ryrenz/status/2130242236021445087"]
fetched_at: "2027-01-02T02:10:50.424784+00:00"
---

# walle

## 出来ること

- ディスク上の不要候補をスキャンし、`walle review`で項目ごとに内容・サイズ・削除しても安全とする理由を確認できる。`c`で整理、`n`でスキップする。`walle note`または`WALLE.md`で保持するファイルやフォルダの希望を伝えられる。メニューバーアプリは10分ごとに確認し、整理可能な容量を表示する。これらはREADMEの説明であり、ここでは実機での動作を検証していない。

## 目的・背景

- Claude CodeやCodexの作業で残るフォルダのundoスナップショット、git pack、`/tmp`の作業コピー、古いworktreeなどがディスク容量を消費する問題に対処する目的。READMEは、利用者自身のClaude CodeまたはCodexを分析に使い、第三者のAIサービスにはファイルを見せないと説明している。

## 依存関係

- 分析を有効にする場合は利用者自身のClaude CodeまたはCodexを使用する。READMEに記載されたソースからのインストールにはXcode command line toolsが必要。

## 実行条件

- macOS 13以降、Apple siliconまたはIntel。README記載のインストーラーは`walle`を`~/.local/bin`、メニューバーアプリを`~/Applications`に配置する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`curl -fsSL https://raw.githubusercontent.com/sidharthrajaram/walle/main/install.sh | bash`でインストールし、`walle review`で候補を確認する。分析方法や保護フォルダなどを設定する場合は`walle setup`を使う。インストールスクリプトはこの審査では実行していない。

## 変更履歴

- 2027-01-02: 初回登録

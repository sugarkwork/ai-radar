---
name: "brain-recall"
genre: "coding-agent"
url: "https://github.com/0xTaoZ/brain-recall"
repo: "0xTaoZ/brain-recall"
license: "MIT"
language: "Python"
created: "2026-12-04"
updated: "2026-12-16"
archived: false
stars: 39
forks: 0
open_issues: 0
commits_30d: 16
commits_90d: 16
commit_cadence: "weekly"
size_kb: 237
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TheArthiAI/status/2133005580415775049"]
fetched_at: "2026-12-26T06:46:31.643816+00:00"
---

# brain-recall

## 出来ること

- READMEによると、Claude Code、Codex、Gemini CLI、OpenCodeなどのセッション履歴と各エージェントのメモリファイルを共有インデックス化し、過去の作業を検索できる。検索結果にはファイルと行の出典情報が付く。Cursorもメモリファイルの共有対象として記載されている。これらはREADMEに記載された機能説明であり、独立した動作確認ではない。

## 目的・背景

- 作者は、エージェントごとに記録が分かれ、過去の作業や判断が新しいセッションから参照しにくい問題に対し、会話履歴を要約・書き換えず検索する仕組みとして開発したと説明している。README掲載の比較値や効果は作者側の説明で、独立検証済みの結果としては扱わない。

## 依存関係

- READMEは依存関係を「none」、実行に必要なものをPython標準ライブラリと記載している。Python 3.11以上が必要とされている。

## 実行条件

- README記載ではPython 3.11以上。導入方法はpipまたはuv tool。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`pip install brain-recall` または `uv tool install brain-recall` を実行し、`brain-recall init` でローカルのセッションとメモリを検出・索引化する。その後、`brain-recall search "why did the container restart" -c` のように検索する。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "skia-pathops"
genre: "other"
url: "https://github.com/fonttools/skia-pathops"
repo: "fonttools/skia-pathops"
license: "BSD-3-Clause"
stars: 62
language: "Cython"
created: "2017-11-07"
updated: "2026-02-16"
forks: 17
open_issues: 15
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 511
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/e1genqq/status/2126431478204567638"]
fetched_at: "2026-11-29T02:39:33.791073+00:00"
---

# skia-pathops

## 出来ること

- Google Skia ライブラリの Path Ops モジュールを Python から利用し、パスの intersection、union、difference、xor を実行できます。

## 目的・背景

- Skia の Path Ops を Python から使うためのバインディングです。

## 依存関係

- ソースからビルドする場合は、最近のバージョンの Cython が必要です。最低バージョンは pyproject.toml を参照するようREADMEに記載されています。

## 実行条件

- READMEには、インストールまたは更新に `pip3 install --upgrade skia-pathops` を使う手順が記載されています。ソースから開発用に導入する場合は、再帰的にcloneした後 `pip install -e .` を実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip3 install --upgrade skia-pathops` を実行してパッケージをインストールします。

## 変更履歴

- 2026-12-04: 初回登録

---
name: "Rerun"
genre: "other"
url: "https://github.com/rerun-io/rerun"
repo: "rerun-io/rerun"
license: "Apache-2.0"
stars: 12030
language: "Rust"
created: "2022-04-08"
updated: "2026-12-21"
forks: 947
open_issues: 1214
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 318319
archived: false
flags: ["unverified"]
risk_notes: "READMEはAPIの変更を予告している。多数のエンティティや数百万点の点群では表示が遅くなる場合がある。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134511108891275353"]
fetched_at: "2026-12-21T10:03:59.513550+00:00"
---

# Rerun

## 出来ること

- 画像、点群、時系列、座標変換、関節状態、動画を記録し、Viewerで同期表示できる。DataFrameやSQLでデータを照会し、学習用にストリーミングできるとREADMEは説明する。

## 目的・背景

- ロボットのセンサー入力や内部状態を時間軸に沿って確認し、誤動作の原因調査や学習・評価用データの抽出に利用する。

## 依存関係

- Python SDKはrerun-sdkとして配布される。RustでViewerをビルドする際、nasm機能を有効にする場合はnasm CLIが必要。省略すると動画デコード性能が低下する可能性がある。

## 実行条件

- Python SDKにはViewerが同梱される。C++とRustではViewerの別途インストールが必要。READMEにはOS別の要件は明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install rerun-sdk` を実行する。
2. Pythonで `import rerun as rr`、`rr.init("rerun_example_app")`、`rr.spawn()` を順に呼ぶ。
3. `rr.set_time("frame", sequence=42)` で時刻を設定し、用意した座標と色を `rr.log("path/to/points", rr.Points3D(positions, colors=colors))` で記録する。

## 変更履歴

- 2026-12-22: 初回登録

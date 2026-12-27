---
name: "Memray"
genre: "other"
url: "https://github.com/bloomberg/memray"
repo: "bloomberg/memray"
stars: 15488
forks: 511
open_issues: 58
size_kb: 34085
language: "Python"
created: "2022-04-08"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 29
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Jackmudr/status/2137029951027290573"]
fetched_at: "2026-12-27T10:55:06.095028+00:00"
---

# Memray

## 出来ること

- Pythonコード、ネイティブ拡張、Pythonインタプリタ内のメモリ割り当てを追跡し、収集したデータからフレームグラフなどのレポートを生成する。READMEはメモリ使用量の原因調査、メモリリークや割り当ての多い箇所の発見に利用できると説明している。

## 目的・背景

- Pythonアプリケーションのメモリ割り当てをプロファイルするツール。CLIとして使えるほか、ライブラリとして細かなプロファイリングにも利用できる。

## 依存関係

- Python 3.9以降が必要。ソースからビルドする場合は、Linuxでlibdebuginfod-devとlibunwind、liblz4が必要。

## 実行条件

- README記載の対応OSはLinuxとmacOS。ほかのプラットフォームにはインストールできないとされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`python3 -m pip install memray`でインストールし、`python3 -m memray run -o output.bin my_script.py`で計測、`python3 -m memray flamegraph output.bin`でHTMLフレームグラフを生成する。

## 変更履歴

- 2026-12-27: 初回登録

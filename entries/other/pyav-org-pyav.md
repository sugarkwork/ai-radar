---
name: "PyAV"
genre: "other"
url: "https://github.com/PyAV-Org/PyAV"
repo: "PyAV-Org/PyAV"
license: "BSD-3-Clause"
stars: 3365
language: "Nim"
created: "2012-11-25"
updated: "2026-12-27"
forks: 479
open_issues: 6
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 19310
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2124457885149049036"]
fetched_at: "2026-12-27T01:21:33.107671+00:00"
---

# PyAV

## 出来ること

- FFmpegライブラリ向けのPythonバインディング。コンテナ、ストリーム、パケット、コーデック、フレームを通じたメディアへのアクセスと、データ変換を提供する。NumPyやPillowなど他のパッケージとのデータ受け渡しにも使える。

## 目的・背景

- FFmpegの機能や制御性をPythonから扱いやすくすることを目指す。メディア処理の複雑さ自体をなくすものではなく、利用者側に判断や責任が残るとREADMEは説明している。

## 依存関係

- Python 3.12以降。README記載のPyPIバイナリwheelにはFFmpegが同梱される。ソースからビルドする場合はFFmpeg関連の開発ファイルが必要で、Git checkoutからのビルドにはNim 2.2以降とnimextも必要。

## 実行条件

- Linux、macOS、Windows向けのPyPIバイナリwheelが案内されている。READMEには`pip install av`またはconda-forge経由のインストール手順がある。ソースビルドの手順はLinux/macOSとWindowsで異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.12以降の環境で、PyPIからインストールする場合は`pip install av`を実行する。

## 変更履歴

- 2026-12-27: 初回登録

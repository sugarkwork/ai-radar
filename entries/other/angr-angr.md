---
name: "angr"
genre: "other"
url: "https://github.com/angr/angr"
repo: "angr/angr"
license: "BSD-2-Clause"
stars: 9505
language: "Python"
created: "2015-08-06"
updated: "2026-12-14"
forks: 1289
open_issues: 874
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 99737
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/0xluffy_eth/status/2131728291124179002"]
fetched_at: "2026-12-14T10:47:11.046427+00:00"
---

# angr

## 出来ること

- 公式READMEでは、バイナリの逆アセンブルと中間表現への変換、プログラム計装、シンボリック実行、制御フロー解析、データ依存解析、値集合解析、逆コンパイルを挙げている。これらはプロジェクトの説明であり、個別バイナリでの精度や実用性は確認していない。

## 目的・背景

- READMEによると、angrはバイナリを読み込み、解析するためのプラットフォーム非依存のフレームワーク。

## 依存関係

- READMEはangrをPython 3ライブラリ群として説明している。その他の依存関係はここに添付されたREADMEからは確認できない。

## 実行条件

- READMEに記載された導入例は、Python 3用の仮想環境を作成し、`python -m pip install angr`を実行する手順。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例：`mkvirtualenv --python=$(which python3) angr && python -m pip install angr`。利用例ではPythonから`angr.Project("angr-doc/examples/defcamp_r100/r100", auto_load_libs=False)`でバイナリを読み込む。記載された手順・例の実行は独立に検証していない。

## 変更履歴

- 2026-12-14: 初回登録

---
name: "PLUMB"
genre: "other"
url: "https://github.com/leejy2006/plumb"
repo: "leejy2006/plumb"
stars: 374
forks: 57
open_issues: 2
size_kb: 70
language: "Python"
created: "2026-12-06"
updated: "2026-12-06"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2133534937139630306"]
fetched_at: "2026-12-25T04:09:41.328400+00:00"
---

# PLUMB

## 出来ること

- ロボットの頭部装着・UMI手持ち・遠隔操作データのパッケージを検査する。READMEによると、映像4系統の完全性・フレーム数・時間長、タイムスタンプ、同期、IMU、手データ、深度、校正ファイル、SHA-256、メタデータなど15項目を確認する。視覚判断や動作層の品質判定は対象外。検査結果は plumb_report.md に保存される。

## 目的・背景

- 納品データのファイル構造と整合性を機械的に検査する。作者は公開データセットでの照合結果を掲載している。SieloRoboticsの233エピソードでは公式指定の異常13件と手修正された注釈異常8件をすべて検出し、誤検出は0件と報告している。これは作者の報告であり、独立実測ではない。

## 依存関係

- 検査ツールはPython標準ライブラリのみとREADMEに記載。サンプルパッケージ生成には ffmpeg が必要で、環境変数 FFMPEG でパスを指定できる。

## 実行条件

- 入力は .egopack。README記載の構造には meta.json、manifest.json、calib/、映像、タイムスタンプ、pose.csv、imu.csv、hand.jsonl、depth/ が含まれる。終了コードは全通過0、FAILあり1、使用法エラー2。対応OSとPythonの最低バージョンはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して plumb ディレクトリへ移動し、python plumb.py check examples/broken.egopack を実行する。READMEでは意図的な異常9項目がFAILになると説明している。サンプルを生成する場合は python examples/make_example.py を実行し、python plumb.py check examples/pass.egopack と異常例を比較する。実データは python plumb.py check path/to/xxx.egopack で検査する。

## 変更履歴

- 2026-12-25: 初回登録

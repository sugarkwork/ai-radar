---
name: "Norfair"
genre: "3d-motion"
url: "https://github.com/tryolabs/norfair"
repo: "tryolabs/norfair"
license: "BSD-3-Clause"
stars: 2711
language: "Python"
created: "2020-07-01"
updated: "2025-04-30"
forks: 280
open_issues: 31
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 521656
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2124457885149049036"]
fetched_at: "2026-12-27T01:21:47.967342+00:00"
---

# Norfair

## 出来ること

- 検出器が出力する (x, y) 座標を受け取り、物体やキーポイントを追跡する。距離関数を指定して追跡方法を定義でき、移動カメラ、外観埋め込みによる再同定、n次元追跡にも対応するとREADMEに記載されている。

## 目的・背景

- 既存の検出器や動画処理パイプラインに追跡機能を追加するための、カスタマイズ可能な軽量ライブラリ。

## 依存関係

- 基本インストールは `pip install norfair`。動画補助機能には `norfair[video]`、MOT評価には `norfair[metrics]` を指定できる。READMEでは動画補助機能がOpenCVを使うと説明されている。

## 実行条件

- README記載の現行対応はPython 3.8以上。Python 3.7はNorfair 2.2.0が最後にテストされた版。ライブラリ自体はGPUを必要としないが、README記載のデモの多くは既定設定で検出器の実行にGPUを必要とする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python環境で `pip install norfair` を実行して導入する。検出器から得た座標をNorfairへ渡して追跡する。具体的な導入・利用例はREADMEのGetting started guideを参照。

## 変更履歴

- 2026-12-27: 初回登録

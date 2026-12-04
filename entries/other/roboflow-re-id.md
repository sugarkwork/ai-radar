---
name: "Roboflow Re-ID"
genre: "other"
url: "https://github.com/roboflow/re-ID"
repo: "roboflow/re-ID"
license: "Apache-2.0"
stars: 146
language: "Python"
created: "2026-07-17"
updated: "2026-11-30"
forks: 14
open_issues: 11
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 21
size_kb: 8108
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/tokufxug/status/2120348468258722017"]
fetched_at: "2026-12-01T04:37:22.998344+00:00"
---

# Roboflow Re-ID

## 出来ること

- 人物 crop を外観埋め込みベクトルに変換し、同一人物の crop 同士が近く、異なる人物の crop 同士が離れるように扱う。検出器由来の `supervision.Detections` または画像ファイルの crop を入力できる。Market-1501・MSMT17での検索評価や、MOT形式動画から切り出した crop の再関連付け評価に対応する。

## 目的・背景

- 人物再識別モデルの読み込みと評価をPythonから行うためのライブラリ。READMEでは、カメラ間の人物検索と時間経過後の人物再認識を評価する用途を説明している。

## 依存関係

- READMEのクイックスタート例では `numpy` と `supervision` を使用する。完全な依存関係一覧はREADME本文では確認できない。

## 実行条件

- Python 3.10以降。事前学習モデルの利用時は `from_pretrained` が指定モデルをダウンロードする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install -U reid` で導入する。`ReIDModel.from_pretrained("osnet_x1_0_msmt17_combineall")` でモデルを読み込み、`extract_embeddings(detections, frame)` または `extract_embeddings_from_paths([...])` で crop の埋め込みを抽出する。

## 変更履歴

- 2026-12-04: 初回登録

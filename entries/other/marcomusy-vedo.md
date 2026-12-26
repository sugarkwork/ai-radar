---
name: "vedo"
genre: "other"
url: "https://github.com/marcomusy/vedo"
repo: "marcomusy/vedo"
license: "MIT"
stars: 2286
language: "Python"
created: "2017-11-10"
updated: "2026-12-23"
forks: 290
open_issues: 178
commits_30d: 45
commit_cadence: "daily"
commits_90d: 87
size_kb: 96022
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132676028384604568"]
fetched_at: "2026-12-26T11:30:51.022587+00:00"
---

# vedo

## 出来ること

- READMEには、STL・OBJ・PLYなどのメッシュや点群、ボリュームデータの読み込み、メッシュの切断・スライス・平滑化、面積・体積・重心・法線・曲率の計算、点群解析、可視化、インタラクティブな3D表示などが記載されています。機能一覧はプロジェクトREADMEの説明です。

## 目的・背景

- 科学的な3Dオブジェクトの解析と可視化を行うPythonモジュールとして紹介されています。

## 依存関係

- READMEはVTK形式のデータ対応とQt5連携を記載していますが、依存パッケージの完全な一覧は提示されたREADME本文から確認できません。

## 実行条件

- READMEのインストール例は `pip install vedo`。Quick StartではPythonから `from vedo import Sphere, show` を使い、3Dウィンドウを表示します。対応OSや追加の実行要件は提示されたREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install vedo` の後、READMEのQuick Start例を実行します。
```python
from vedo import Sphere, show

sphere = Sphere().c("tomato")
show(sphere, axes=1).close()
```

## 変更履歴

- 2026-12-26: 初回登録

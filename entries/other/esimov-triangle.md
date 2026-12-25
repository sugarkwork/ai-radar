---
name: "Triangle"
genre: "other"
url: "https://github.com/esimov/triangle"
repo: "esimov/triangle"
license: "MIT"
stars: 2071
language: "Go"
created: "2017-08-26"
updated: "2026-12-07"
forks: 110
open_issues: 2
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 18524
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/awe0_io/status/2136432998702633302"]
fetched_at: "2026-12-25T22:23:03.239516+00:00"
---

# Triangle

## 出来ること

- 入力画像を三角形タイルで構成された抽象画像に変換する。READMEによると、ぼかし、グレースケール化、Sobelフィルターによるエッジ抽出などを経てDelaunay三角形分割を行う。画像形式での出力に加え、SVG出力、ディレクトリ内画像の並列処理、パイプ入出力にも対応すると記載されている。

## 目的・背景

- 写真や画像を三角形ベースの抽象的な見た目に加工するためのCLIおよびGoライブラリ。

## 依存関係

- READMEには依存パッケージや必要な外部サービスの一覧は記載されていない。

## 実行条件

- READMEには `go install github.com/esimov/triangle/v2/cmd/triangle@latest` による導入例がある。Homebrewでの導入とリリース済みバイナリの入手方法も案内されている。対応OSや必要なGoのバージョンはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `go install github.com/esimov/triangle/v2/cmd/triangle@latest` で導入し、`triangle -in samples/input.jpg -out output.svg` のように入力と出力を指定する。`-pts` で最大点数、`-bl` でぼかし半径、`-wf` でワイヤーフレーム表示を調整できる。

## 変更履歴

- 2026-12-25: 初回登録

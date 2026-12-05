---
name: "Noxe Pixel Engine"
genre: "other"
url: "https://github.com/danieljan-design/noxe-pixel-engine"
repo: "danieljan-design/noxe-pixel-engine"
license: "MIT"
stars: 63
language: "JavaScript"
created: "2026-11-05"
updated: "2026-11-08"
forks: 9
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 1872
archived: false
flags: ["unverified"]
risk_notes: "記載された機能・条件はREADME上の説明。実機での動作や書き出し品質は独立確認していない。READMEの末尾が途中で切れているため、そこで説明が続く内容は確認対象外。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119610932213268503"]
fetched_at: "2026-11-22T16:13:55.752288+00:00"
---

# Noxe Pixel Engine

> 出典の確認日時: 2026-11-22 16:13 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ブラウザーで3Dジオラマをピクセルアート調にリアルタイム描画する。時刻や天候を変更し、各シーン固有のボタンを操作できる。MP4はオフライン描画で60 fps、H.264映像とAAC音声として書き出す仕様。画像・モデル・音声ファイルを読み込まず、シーンと音はコードから生成するとREADMEにある。

## 目的・背景

- コードで構成した3Dジオラマを、ピクセルアートの静止画や動画として扱うブラウザーエンジン。READMEではデモ動画やSNS向け出力を用途として説明している。

## 依存関係

- three.jsを使用。実行にはPython 3と最近のChromeまたはEdgeが必要で、MP4書き出しにはWebCodecsを使う。

## 実行条件

- パソコンでChromeまたはEdgeを使うことを推奨。Python 3でリポジトリのルートから `python3 tools/serve.py` を実行し、ブラウザーで配信されたページを開く。READMEは任意の静的ファイルサーバーでもよいとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は `git clone https://github.com/danieljan-design/noxe-pixel-engine.git`、`cd noxe-pixel-engine`、`python3 tools/serve.py`。表示後、キー1〜4で時間帯、5〜0で天候、`[` / `]`でシーンを切り替える。`G`でデモ動画、`T`で操作列の録画、`R`でライブ録画を開始する。

## 変更履歴

- 2026-12-05: 初回登録

---
name: "SixthView Benchmark"
genre: "eval"
url: "https://github.com/facebookresearch/sixthview_benchmark"
repo: "facebookresearch/sixthview_benchmark"
license: "unknown"
stars: 1
language: "Python"
created: "2026-10-28"
updated: "2026-12-23"
forks: 1
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 429515
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのREADMEはCC BY-NC 4.0として商用利用不可と記載。実用性や再現性は独立検証していない。READMEで案内されたGitHub Pagesの公開状態は確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124231122083037620"]
fetched_at: "2026-12-26T15:39:34.065801+00:00"
---

# SixthView Benchmark

## 出来ること

- ブロック片を組み合わせた立体の複数方向の画像・テキストから、隠された面のグリッドを予測する視覚言語モデルの評価用データセット。各例のモデル入力、参照画像、3D構造、期待出力を提供する。

## 目的・背景

- 空間推論を評価するベンチマーク。テキストのみ、複数画像のみ、テキストと複数画像、結合画像の各入力形式を用意し、隠された面の予測を比較できる。

## 依存関係

- ベンチマークの読み込みと評価データ利用に追加依存関係が必要とはREADMEに記載されていない。検証スクリプトにはPython 3.10以降が必要。ドキュメントサイトのローカルビルドにはNode.js 22以降が必要。

## 実行条件

- リポジトリをcloneし、`benchmark/inputs.jsonl`と`benchmark/golden.jsonl`を`id`で結合して利用する。入力画像のパスは`benchmark/`基準。検証は`python scripts/check_benchmark.py`で実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/facebookresearch/sixthview_benchmark.git`で取得し、`benchmark/inputs.jsonl`を読み込む。画像パスを`benchmark/`基準で解決し、評価時に`benchmark/golden.jsonl`を`id`で結合する。

## 変更履歴

- 2026-12-26: 初回登録

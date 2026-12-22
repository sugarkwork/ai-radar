---
name: "charbaby"
genre: "3d-motion"
url: "https://github.com/directed-games/charbaby"
repo: "directed-games/charbaby"
license: "MIT"
stars: 223
language: "Python"
created: "2026-12-14"
updated: "2026-12-20"
forks: 23
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 19902
archived: false
flags: ["unverified"]
risk_notes: "READMEでは開発中とされ、独立した人間によるビジュアルレビューはまだなく、新規の一連のビルドも今後のロードマップ項目です。品質や実用性は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/MengTo/status/2135237208529666233"]
fetched_at: "2026-12-22T09:04:43.215520+00:00"
---

# charbaby

## 出来ること

- 公式READMEの説明では、複数の参照写真からリグ付き・テクスチャ付きの3Dキャラクターを作成し、GLB、FBX、USD形式などで出力する。対象出力先としてThree.js / WebGPU、Blender / Cycles、Unreal Engine、Directed Workbenchを挙げている。これらはREADMEに記載された機能であり、独立した品質評価ではない。

## 目的・背景

- READMEでは、charbabyを参照写真からキャラクターを作る開発中のプロジェクトと説明している。作者によると、多くの工程は実装上完了している一方、独立した人間によるビジュアルレビューはまだなく、新規のエンドツーエンドビルドをロードマップに掲げている。

## 依存関係

- README記載の要件はPython 3.12以上、Blender（Blender 5.3で開発。既定のmpfb2_hd_v1ベースメッシュにはBlenderのMPFB2拡張が必要）。顔フィットとMarigoldにはNVIDIA GPUとCUDAを使用し、CPU実行も可能だが低速とされる。Rustツールチェーンは任意で、ない場合はNumPyにフォールバックする。

## 実行条件

- READMEではWindows 11のPowerShellで開発したとし、macOS/Linuxでも手順を案内しているが、両OSでは問題が残る可能性があると記載。MacではCUDAを使えないためCPU経路を使う。実行前に`charbaby doctor`でBlenderやCUDAなどの状態を確認する手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 参照画像（PNG/JPG/JPEG/WebP/BMP）をフォルダーに置き、`front.png`、`three_quarter_left.png`、`profile_left.png`、`back.png`のように視点が分かる名前を付ける。README記載の手順は、リポジトリをcloneし、Python仮想環境を作成して有効化し、`python -m pip install -e ".[dev,gpu]"`を実行。その後、`charbaby init out/demo path/to/refs --name demo`、`charbaby build out/demo --from ingest --to eval --pipe deterministic`、`charbaby deliver out/demo`を実行する。READMEによれば、評価結果は`05_eval/compare_sheet.png`と`05_eval/metrics.json`で確認し、deliverでGLB/FBX/USDなどを書き出す。これは文書に記載された手順であり、実行確認済みではない。

## 変更履歴

- 2026-12-22: 初回登録

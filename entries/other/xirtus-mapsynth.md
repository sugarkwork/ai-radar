---
name: "MapSynth"
genre: "other"
url: "https://github.com/xirtus/Mapsynth"
repo: "xirtus/Mapsynth"
license: "MPL-2.0"
stars: 1008
language: "Rust"
created: "2026-12-18"
updated: "2026-12-27"
forks: 56
open_issues: 0
commits_30d: 39
commit_cadence: "daily"
commits_90d: 39
size_kb: 27903
archived: false
flags: ["unverified"]
risk_notes: "生成時間やスキャンとの類似度はREADME内の作者報告で、独立検証は未確認。READMEは近距離では bark・grass・rock の形状が合成的に見えると記載している。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2136956472177103136"]
fetched_at: "2026-12-27T11:57:04.816475+00:00"
---

# MapSynth

## 出来ること

- 表面の形成過程をシミュレートして、albedo、OpenGL normal、roughness、height のマップを生成するRust製ツール。READMEにはbark、岩、森林床などの生成例、プリセット利用、スキャン画像からのプリセットフィット手順がある。生成マップはPoly Havenのスキャン素材に似たファイル名で出力できる。

## 目的・背景

- 写真スキャン素材を配布する代わりに、表面が形成される過程を数式・シミュレーションで表現し、任意解像度やseed違いの素材を生成することを目指す。README記載の比較・品質評価は作者による報告。

## 依存関係

- READMEにはRustプロジェクトとしてCargoで実行する方法と、Rustライブラリとしての利用例が記載されている。個別の外部依存パッケージ一覧はREADMEに記載なし。

## 実行条件

- READMEのCLI例は `cargo run --release`。`gen` は出力先、任意でサイズ・seed・素材を指定できる。例として1024²素材の生成や、スキャン参照画像を使う `ab` / `fit` コマンドがある。OS別の条件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README例に従い、リポジトリで `cargo run --release -- gen --out out/ --size 2048 --seed 7 --mats bark,rock_face` を実行すると、指定素材の各種PNGマップを出力する。プリセットを1つ生成する例は `cargo run --release -- preset pine_bark --size 2048 --out out/`。

## 変更履歴

- 2026-12-27: 初回登録

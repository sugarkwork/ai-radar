---
name: "WindSplat"
genre: "3d-motion"
url: "https://github.com/waltwildwest/wind-splat"
repo: "waltwildwest/wind-splat"
license: "MIT"
stars: 23
language: "C++"
created: "2026-12-29"
updated: "2026-12-29"
forks: 4
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 27373
archived: false
flags: ["unverified"]
risk_notes: "Experimental v0.6.0。README掲載の圧縮率は記載されたサンプルと比較条件に限られ、他のシーンに一般化できない。READMEの手順や結果は独立実測として確認していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138470231475433540"]
fetched_at: "2026-12-31T07:36:59.529279+00:00"
---

# WindSplat

## 出来ること

- アニメーションGaussian splatのレコードをロスレス圧縮し、キーフレームと差分パケットを使って任意の描画へシークできるとREADMEは説明している。C++リーダー、Godot例、対応Mac向けの任意のMetalリーダーを掲載。Showaサンプルでは39.04 MBのレコードをシーク索引込み7.81 MBに圧縮したと報告している。

## 目的・背景

- 点数やフットプリントが動きに応じて変わる描画を圧縮するため、次フレームの位置や形状などを予測して補正情報を保存する設計。圧縮前のsplatレコードの復元はロスレスだが、動画からsplatレコードを作る工程は別のロッシーな工程とREADMEに明記されている。

## 依存関係

- README記載: C++17コンパイラ、CMake 3.20以上、Zstandard開発ファイル。エントロピー符号化にrANSとZstandardを使用。

## 実行条件

- リトルエンディアン環境が必要。Ubuntuではbuild-essential、cmake、libzstd-dev、macOSではCommand Line Developer Tools、cmake、zstdを案内。Godot例とMetalリーダーの詳細な要件はREADME内の各資料を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README例: `cmake -S . -B build -DCMAKE_BUILD_TYPE=Release`、`cmake --build build --parallel 2`。ヘッダなし32-byteレコードの連番フレームは `build/wsp pack shot.wsp --fps 24000/1001 --group 6 frames/*.splat` でパックできる。`build/wsp verify shot.wsp` で検証する手順も掲載。CLIはローカルファイルを開く。

## 変更履歴

- 2026-12-31: 初回登録

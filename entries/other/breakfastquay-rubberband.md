---
name: "Rubber Band Library"
genre: "other"
url: "https://github.com/breakfastquay/rubberband"
repo: "breakfastquay/rubberband"
license: "GPL-2.0"
stars: 819
language: "C++"
created: "2016-02-03"
updated: "2025-03-03"
forks: 134
open_issues: 43
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4341
archived: false
flags: ["unverified"]
risk_notes: "GPL（GPL-2.0以降）で配布され、別ライセンスで利用するには商用ライセンスが必要とREADMEに記載。依存ライブラリはビルド設定により異なる。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/flxrnc/status/2120237588594217105"]
fetched_at: "2026-11-30T07:44:47.287645+00:00"
---

# Rubber Band Library

## 出来ること

- 音声録音のテンポとピッチを独立して変更できる。コマンドラインツールでは `-t` で時間比、`-p` で半音単位のピッチ変更を指定する。ライブラリには一般的な時間・ピッチ操作用の `RubberBandStretcher` と、ブロック単位のピッチシフト用の `RubberBandLiveShifter` がある。

## 目的・背景

- 音声処理用のライブラリおよびユーティリティプログラム。READMEではR3エンジンは多くの素材でR2より高品質な結果を出す一方、CPU使用量が大きいと説明している。

## 依存関係

- コマンドラインツールは音声ファイル読み込みにlibsndfileを必要とする。LADSPA/LV2プラグインにはそれぞれのSDKヘッダー、VampプラグインにはVamp SDKが必要。ライブラリ本体はビルド設定によって外部リサンプラーやFFTコードに依存する場合がある。詳細はREADMEが案内する `COMPILING.md` を参照。

## 実行条件

- C++ APIのヘッダーは `rubberband/` 以下にあり、C言語バインディングもある。CバインディングはC++実装を包むため、C++標準ライブラリとのリンクが必要。GPLの条件に加え、ビルド設定に応じた依存ライブラリ各自のライセンス条件を確認する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI例：`rubberband -t 1.5 -p 2.0 test.wav output.wav`。入力を元の1.5倍の長さにし、ピッチを2半音上げて出力する例。追加オプションは `rubberband -h` で確認できる。

## 変更履歴

- 2026-12-04: 初回登録

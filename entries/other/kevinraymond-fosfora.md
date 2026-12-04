---
name: "Fosfora"
genre: "other"
url: "https://github.com/kevinraymond/fosfora"
repo: "kevinraymond/fosfora"
stars: 90
forks: 7
open_issues: 44
size_kb: 126326
language: "Rust"
created: "2026-02-26"
updated: "2026-11-19"
archived: false
license: "Apache-2.0"
commits_30d: 16
commits_90d: 100
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/awe0_io/status/2120072720465477936"]
fetched_at: "2026-11-28T01:13:09.527811+00:00"
---

# Fosfora

## 出来ること

- 再生中の音楽に同期するビジュアルを作成し、ライブ演奏に利用できる。READMEによると、エフェクト、最大8レイヤーの合成、MIDI・OSC・スマートフォンのブラウザーからの操作、ウェブカメラ入力、NDI・Spout・Syphon・仮想カメラへの出力、録画機能がある。

## 目的・背景

- READMEでは、コードやプロジェクト設定なしで起動して音楽に反応させられ、必要に応じて各種パラメーターを調整できる音楽ビジュアライザーとして紹介されている。機能・効果の記述はREADMEに基づくもので、独立した実機検証ではない。

## 依存関係

- 配布版はmacOS、Windows、Linux向けとして案内されている。README記載のソースビルドではRust 1.97以上とVulkan対応GPUが必要。追加機能ごとにffmpeg、NDI runtime、Linuxのlibclang-devやv4l-utilsなどが必要になる場合がある。

## 実行条件

- READMEによると、NDI出力には無料のNDI runtime、Linuxの仮想カメラにはv4l2loopbackカーネルモジュールが必要。Spout（Windows）とSyphon（macOS）は追加インストールなしで使えると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、GitHub ReleasesからOS向けの配布版を入手して起動し、音声入力を設定して音楽を再生する。エフェクトを選び、Fキーで全画面出力できる。ソースから試す場合は、Rust 1.97以上とVulkan対応GPUを用意し、README記載のコマンドでビルド・起動する。

## 変更履歴

- 2026-12-04: 初回登録

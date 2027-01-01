---
name: "紐と布の試着室 (Fabric Simulator)"
genre: "3d-motion"
url: "https://github.com/gmmsys/Fabric-Simulator"
repo: "gmmsys/Fabric-Simulator"
stars: 95
forks: 12
open_issues: 0
size_kb: 31687
language: "JavaScript"
created: "2026-12-31"
updated: "2027-01-01"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Jackmudr/status/2138971779020550463"]
fetched_at: "2027-01-01T19:52:20.340485+00:00"
---

# 紐と布の試着室 (Fabric Simulator)

## 出来ること

- 紐の結び目を引いてほどき、布の傾きや落下を好きな角度から確認できる。紐を引く操作と片方だけほどいた状態の布の動きはリアルタイム。Web版では最後の結び目をほどいた後の落下に事前計算した記録を使い、mainブランチとZIP版では落下もリアルタイムで計算する。

## 目的・背景

- 結び目をほどく途中の布の変化や、最後の紐を外した後の落下を確認するためのシミュレーター。READMEによると、Web版で落下を事前計算しておくことで再生時の布や紐の衝突計算を減らし、スマートフォンでも滑らかに動きやすくしている。

## 依存関係

- READMEには、Three.js r188とOrbitControlsをvendorに同梱していると記載。任意のWebAssembly SIMD処理が利用できないブラウザではJavaScript実装を使う。プレイにコンパイラは不要。

## 実行条件

- ZIPを展開するかGitでクローンし、フォルダ構成を保ったままindex.htmlを開く。ビルド、パッケージのインストール、外部APIキーは不要。WebGL 2とDecompressionStreamに対応した最近のブラウザが必要。静的サイトとして公開することもできる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ZIPを展開するかリポジトリをクローンする。
2. index.htmlと同じ階層のフォルダを一緒に置く。
3. WebGL 2とDecompressionStream対応ブラウザでindex.htmlを開く。
4. 「チュートリアル」を押し、光る丸を矢印の方向へ引く。視点回転、拡大縮小、移動はPCではドラッグとホイール、スマートフォンでは指の操作で行う。

## 変更履歴

- 2027-01-01: 初回登録

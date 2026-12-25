---
name: "Billiards"
genre: "other"
url: "https://github.com/tailuge/billiards"
flags: ["unverified"]
risk_notes: "元投稿が述べる決定論的実行、Nodeでのヘッドレス実行、強化学習・合成データ生成用途は添付READMEでは確認できない。記録ショットから推定する具体的な手順も不明。"
repo: "tailuge/billiards"
stars: 291
forks: 77
open_issues: 13
size_kb: 45180
language: "TypeScript"
created: "2015-01-31"
updated: "2026-12-25"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123619844734038031"]
fetched_at: "2026-12-25T08:22:20.701113+00:00"
---

# Billiards

## 出来ること

- ブラウザでナインボール、スヌーカー、スリークッションなどをプレイできる。ブレイクの記録・再生、リプレイリンクの共有、物理図の表示、定数の調整に対応するとREADMEは説明している。スピン、クッション反射、球間摩擦による衝突時の進行方向のずれを扱う物理式も掲載されている。

## 目的・背景

- 球の滑り・転がり・衝突を扱う物理モデルを、WebGLを使ったゲームとして可視化する。READMEは論文を参照し、衝突モデルのコードと論文の整合性を確認する図へのリンクを掲載している。

## 依存関係

- 3D描画にthree.jsを使用。オンラインの2人対戦にはnchan nginxサーバーを使用すると記載されている。ローカル開発に必要なパッケージのバージョンは添付READMEに記載がない。

## 実行条件

- プレイにはWebGL対応のモダンブラウザを使用する。READMEはデスクトップとモバイルの主要ブラウザ、Linux、macOS、Windowsを対象としている。ブラウザ版はインストール不要。任意のクライアントは別リポジトリで配布されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- https://billiards.tailuge.workers.dev/?practice=true を開き、ナインボールのブレイクを試す。READMEによればリプレイリンクを共有できる。物理の確認には https://tailuge.github.io/billiards/dist/diagrams/diagrams を開く。スリークッションのパラメータ調整には https://tailuge.github.io/billiards/dist/fit/viewer を参照する。

## 変更履歴

- 2026-12-25: 初回登録

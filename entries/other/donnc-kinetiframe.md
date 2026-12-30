---
name: "KinetiFrame"
genre: "other"
url: "https://github.com/DonnC/kinetiframe"
flags: ["unverified"]
risk_notes: "READMEによると安定版は未リリースで、キャラクターのセットアップ、絵の変形、動作編集には実機での改善が必要。"
repo: "DonnC/kinetiframe"
stars: 28
forks: 12
open_issues: 8
size_kb: 218277
language: "Kotlin"
created: "2026-10-21"
updated: "2026-12-02"
archived: false
license: "Apache-2.0"
commits_30d: 11
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2125801729048354885"]
fetched_at: "2026-12-30T01:19:18.519161+00:00"
---

# KinetiFrame

## 出来ること

- 手描きのコマ送りアニメーションと、骨格を持つ2Dキャラクターの動きを組み合わせられる。READMEによると、手をドラッグすると腕が追従する操作、リアルタイムの動作記録と再利用、音声録音、カメラ操作、MP4出力に対応する。編集可能なプロジェクトは.kframe、スタンプパックは.kpack形式で共有できる。サンプルキャラクターTaviも同梱される。

## 目的・背景

- 手描きのフレームとリグ付きキャラクターを一つのシーンに組み合わせるAndroid向け制作アプリ。READMEはオフラインで動作し、アカウント不要と説明している。

## 依存関係

- ソースからのビルドにはJDK 17とAndroid SDK platform 37が必要。Gradleはラッパーによってダウンロードされる。

## 実行条件

- Android 9（API 28）以降。READMEはスマートフォンまたはタブレットとスタイラスの利用を推奨している。安定版は未リリースで、開発ビルドが公開されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリのReleasesから開発ビルドを入手し、Android 9以降の端末にインストールする。付属のTaviやサンプルシーンを使ってキャラクターのポーズや動きを試し、シーンをMP4として書き出せる。

## 変更履歴

- 2026-12-30: 初回登録

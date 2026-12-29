---
name: "bloody3d"
genre: "3d-motion"
url: "https://github.com/sylvanismm/bloody3d"
repo: "sylvanismm/bloody3d"
stars: 15
forks: 2
open_issues: 0
size_kb: 2535
language: "PowerShell"
created: "2026-12-27"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/dextune/status/2137941727130550783"]
fetched_at: "2026-12-29T19:29:52.609991+00:00"
---

# bloody3d

## 出来ること

- 形状、切り抜き、ロフト、材質などをスクリプトで指定して3Dソリッドを作成するツール。READMEによると、各パーツの寸法、体積、三角形数、watertight状態などを出力し、GLB・STL・PNGに書き出せる。保存に追従するブラウザビューアも備える。

## 目的・背景

- コーディングエージェントがテキストから3Dモデルを作成し、寸法を確認できるワークショップとして設計されている。READMEではBlenderを必要としないと説明している。

## 依存関係

- READMEはBlood 0.0.23への固定を指定している。ビルド手順ではGitとClangを使用し、WindowsではMicrosoftのC++ビルドツール、Linux・macOSではcurlも挙げている。

## 実行条件

- 作者はWindows 11でテスト済み、Linux x86-64はUbuntu 26.04でビルドとテストが通ったと報告している。Linuxにはデスクトップウィンドウがなく、ブラウザビューアを使う。Apple Silicon搭載のmacOS 15はビルド可能と見込まれるものの、README上は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのOS別手順に従ってBlood 0.0.23とビルドに必要なツールを用意し、リポジトリをcloneする。ディレクトリ内で `blood pkg fetch`、`blood build --release -o bloody3d` を実行する（Windowsの出力名は `bloody3d.exe`）。その後 `bloody3d eval examples/pocket_radio.b3d --render radio.png` でサンプルを評価する。READMEは10行の `"watertight":true` と画像の生成を確認方法として示している。

## 変更履歴

- 2026-12-29: 初回登録

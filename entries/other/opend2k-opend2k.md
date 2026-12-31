---
name: "OpenD2K"
genre: "other"
url: "https://github.com/OpenD2K/opend2k"
repo: "OpenD2K/opend2k"
license: "GPL-3.0"
stars: 641
language: "C++"
created: "2026-11-08"
updated: "2026-12-27"
forks: 50
open_issues: 45
commits_30d: 96
commit_cadence: "daily"
commits_90d: 100
size_kb: 201532
archived: false
flags: ["unverified"]
risk_notes: "READMEでは0.0.8と記載されている一方、対象リリースの詳細な配布条件や依存関係全体は添付本文だけでは確認できない。ゲームデータは別途ユーザー自身のDune 2000コピーが必要で、OpenD2Kには含まれない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2126028217332937140"]
fetched_at: "2026-12-31T09:55:13.733964+00:00"
---

# OpenD2K

## 出来ること

- Dune 2000のゲームロジックを再実装したネイティブ版。READMEはオリジナル準拠のゲームプレイ、Enhanced 2D、地形の起伏・光と影・回転および傾斜カメラを備える3Dモード、任意地点でのセーブ、キャンペーン、スカーミッシュ、マルチプレイなどを説明している。3D描画APIはMetal、Direct3D 12、Vulkan。

## 目的・背景

- READMEによると、元の実行ファイルの調査に基づいてC++20とSDL3でゲームロジックを再実装し、元のルールや既知の挙動を再現することを目指す。OpenRAのDune 2000 modとは別プロジェクトと明記されている。

## 依存関係

- READMEはC++20およびSDL3を使用すると記載。必要なゲームデータは利用者自身のDune 2000コピーから読み込む。ゲームデータは同梱されない。

## 実行条件

- README記載の対象はmacOS 11以降（Apple Silicon・Intel）、Windows 10 (1903) / 11 x64、Linux、Android、iPad、iPhone。3DはMetal、Direct3D 12またはVulkanを使用する。Windows 7/8.1はプレイヤーから動作報告があるが開発者は未テストと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Releasesから対象OS用の配布物を入手して起動し、自分のDune 2000のCD/ISO、インストール済みゲームフォルダ、または対応するGruntmods Editionインストーラーを選択する。起動後にグラフィック設定からOriginal、Enhanced 2D、3Dを選べる。

## 変更履歴

- 2026-12-31: 初回登録

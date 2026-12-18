---
name: "Bitty Engine"
genre: "other"
url: "https://github.com/paladin-t/bitty"
repo: "paladin-t/bitty"
stars: 353
forks: 26
open_issues: 0
size_kb: 60554
language: "C++"
created: "2020-10-22"
updated: "2026-12-06"
archived: false
license: "BSD-3-Clause"
commits_30d: 1
commits_90d: 15
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
risk_notes: ""
sources: ["https://x.com/dextune/status/2121928703701659710"]
fetched_at: "2026-12-18T20:09:19.283925+00:00"
---

# Bitty Engine

## 出来ること

- Luaで2Dゲームを作成できるオープンソースのエンジン兼フレームワーク。コード・画像・マップなどのエディターと、ブレークポイント、変数確認、ステップ実行、コールスタック確認に対応するデバッガーを内蔵。READMEでは、Windows、MacOS、Linux、HTML（WebAssembly）向けのスタンドアロンバイナリを作成でき、コードとアセットの難読化機能があると説明している。

## 目的・背景

- ゲーム開発、プロトタイプ、ゲームジャムなどに使う2Dゲーム制作環境として説明されている。空のプロジェクトのパッケージサイズは約10MBとの記述がある。これらは公式READMEの説明であり、独立した実測結果ではない。

## 依存関係

- ソースからビルドする場合、READMEではC++14対応コンパイラーを要求している。WindowsはVisual Studio（C++開発ツール）、LinuxはCMakeとGCC、MacOSはXcodeを挙げている。

## 実行条件

- ビルド済みバイナリはSteamとitch.ioで配布されている。READMEには、起動時に実行ファイルの相対パス「../data」または「../data.bit」からプロジェクトを読み込み、該当データがなければプログラム可能なワークスペースを表示するとある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Getting Bitty Engine」にあるSteamまたはitch.ioの配布先からビルド済みバイナリを入手する。ソースからビルドする場合は `git clone https://github.com/paladin-t/bitty.git` で取得し、対象OS別のREADME記載手順に従う。

## 変更履歴

- 2026-12-18: 初回登録

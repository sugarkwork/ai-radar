---
name: "openblack"
genre: "other"
url: "https://github.com/openblack/openblack"
flags: ["unverified"]
risk_notes: "原作ゲームの資産が必要。実験的ビルドは起動に独自パッチが必要な場合がある。"
repo: "openblack/openblack"
stars: 1630
forks: 106
open_issues: 116
size_kb: 11422
language: "C++"
created: "2018-01-15"
updated: "2026-12-01"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 64
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2123015868812833124"]
fetched_at: "2026-12-23T22:39:10.883511+00:00"
---

# openblack

## 出来ること

- Black & White（2001）のゲームエンジンを現代的なC++で再実装する。OpenGLとVulkanの描画に対応。Linux、Windows、macOS向けのビルドへのリンクがある。原作ゲームの資産が必要。

## 目的・背景

- 原作のゲーム資産を利用して、オープンソースのエンジンでBlack & Whiteを動かすことを目指す。機能追加、バグ修正、ファイル形式の文書化も募集している。

## 依存関係

- ソースからのビルドにはCMakeとC++コンパイラを使用する。READMEは新規利用者にvcpkgを推奨。システムライブラリを使う構成もある。

## 実行条件

- READMEの標準配布リンクはLinux、Windows、macOSのamd64向け。Windows x86/arm64、Android、iOSなどは実験的扱い。ソースビルドのVS Code手順ではCMake 3.20以上を指定している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 原作ゲームの資産を用意する。
2. READMEのPre-built Binariesから対象OSの配布リンクを選ぶ。
3. ソースからビルドする場合は `git clone --recursive https://github.com/openblack/openblack.git` を使用する。
4. CMakeで `ninja-multi-vcpkg` プリセットを選択する。利用可能なプリセットは `cmake --list-presets` で確認できる。

## 変更履歴

- 2026-12-23: 初回登録

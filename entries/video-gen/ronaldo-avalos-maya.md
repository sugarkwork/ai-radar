---
name: "Maya"
genre: "video-gen"
url: "https://github.com/ronaldo-avalos/Maya"
flags: ["unverified"]
risk_notes: "READMEではタップ演出は手動配置。自動タップ検出は今後の機能案として記載されている。"
repo: "ronaldo-avalos/Maya"
stars: 1108
forks: 63
open_issues: 6
size_kb: 22436
language: "Swift"
created: "2026-05-17"
updated: "2026-08-23"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ruyi3699/status/2133461191045304784"]
fetched_at: "2026-12-25T05:54:27.752914+00:00"
---

# Maya

## 出来ること

- 画面録画をiPhone 15/16/17 Pro、iPad Pro 11インチ（横向き）、MacBook Pro 14のフレームで包める。汎用フレームや枠なしも選択可能。背景、トリミング、0.25〜4倍速、ズーム、手動配置のタップ演出を編集できる。背景付きはH.264のMP4、透過はHEVC＋アルファのMOVで書き出す。

## 目的・背景

- 作者は、画面録画から製品紹介、SNS投稿、アプリ内チュートリアル向けの動画を制作する用途を挙げている。

## 依存関係

- SwiftUI、AppKit、AVFoundation、Core Image、Metal、VideoToolboxを使用するとREADMEに記載。

## 実行条件

- macOS 26.3以降。ソースからのビルドにはXcode 26.5以降。入力はMP4またはMOVの画面録画。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの配布リンクからMaya.dmgを取得して起動する。画面録画をドロップし、端末と背景を選ぶ。必要に応じてタイムラインで速度、ズーム、タップを設定し、書き出す。ソースからはリポジトリをcloneし、Maya.xcodeprojをXcodeで開いて⌘Rを押す。

## 変更履歴

- 2026-12-25: 初回登録

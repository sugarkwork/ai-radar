---
name: "Flare Engine"
genre: "other"
url: "https://github.com/flareteam/flare-engine"
repo: "flareteam/flare-engine"
license: "GPL-3.0"
stars: 1329
language: "C++"
created: "2012-09-17"
updated: "2026-12-27"
forks: 245
open_issues: 85
commits_30d: 23
commit_cadence: "daily"
commits_90d: 55
size_kb: 31354
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125409140055097427"]
fetched_at: "2026-12-28T09:32:10.853097+00:00"
---

# Flare Engine

## 出来ること

- シングルプレイヤー向け2DアクションRPG用のランタイムエンジン。INI形式の設定ファイルなどでゲーム内容を変更でき、マップ作成にはTiledとFlare Tiled Toolsを利用できる。エンジン単体は完成したゲームではない。

## 目的・背景

- 既存のゲームやエンジンの再実装ではなく、アクションRPGジャンルを探求するプロジェクト。複数の実ゲームを作り、共通して再利用できるコードからエンジンを構成する方針。

## 依存関係

- ソースからのビルドにはSDL2、SDL2_image、SDL2_mixer、SDL2_ttfを使用する。

## 実行条件

- ランタイムはC++製。設定ファイルはLinux/macOS/Unix、Windows、Snap、Flatpakで案内された場所に保存される。ビルド手順はINSTALL.engine.mdを参照。

対応言語: READMEの翻訳状況表には複数言語が掲載され、日本語（ja）は44%と記載されている。これは翻訳の進捗であり、機能全体の言語対応範囲を示すものではない。（出典: https://github.com/flareteam/flare-engine）
日本語対応: READMEの翻訳状況表では日本語（ja）は44%完了と記載。翻訳進捗の数値であり、日本語対応の完全性は示さない。（出典: https://github.com/flareteam/flare-engine）

## 最短手順

- README記載のビルド案内に従いINSTALL.engine.mdを参照する。ゲームデータはINI形式などのファイルで扱い、マップ作成にはTiledとFlare Tiled Toolsを使用する。起動時は--helpでコマンドラインオプションを確認できる。

## 変更履歴

- 2026-12-28: 初回登録

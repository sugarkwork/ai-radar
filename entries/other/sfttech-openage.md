---
name: "openage"
genre: "other"
url: "https://github.com/SFTtech/openage"
repo: "SFTtech/openage"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEによると現時点でゲームプレイは基本的に機能しない。プレイにはAoE 1/2の原作またはDefinitive Editionが必要で、原作の音声・画像素材は同梱されない。 GitHub APIでライセンスを確認できていません。"
stars: 14713
forks: 1303
open_issues: 209
size_kb: 19746
language: "Python"
created: "2013-11-03"
updated: "2026-12-23"
archived: false
commits_30d: 12
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2123997332286972262"]
fetched_at: "2026-12-26T08:26:40.850155+00:00"
---

# openage

## 出来ること

- Genie Engineのクローンを目指すエンジン。nyan形式による改造、統合PythonコンソールとAPI、PythonでのAIスクリプトをプロジェクトの目標として掲げている。READMEでは現在のゲームプレイは基本的に機能しないと説明されている。

## 目的・背景

- Age of Empires、Age of Empires II (HD)、Star Wars: Galactic Battlegroundsで使われるGenie Engineのオープンな再実装を目指すボランティアプロジェクト。

## 依存関係

- READMEの技術構成にはC++26のエンジンコア、Python 3のスクリプト・変換・コンソール等、Cython、Qt 6、CMake、OpenGL、Opus、nyanが記載されている。ビルド依存関係の詳細はREADMEからリンクされたdoc/building.mdを参照。

## 実行条件

- ソースからビルドする場合、リポジトリを取得して対象プラットフォームの依存関係を導入し、`./configure --download-nyan`、`make`を実行する。起動例は`cd bin && ./run main`。原作ゲームまたはDefinitive Editionが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneする。2. `doc/building.md`に従って依存関係を導入する。3. `./configure --download-nyan`、`make`を実行する。4. `cd bin && ./run main`で起動する。原作ゲーム素材の変換にはREADME記載のconvert scriptを使う。

## 変更履歴

- 2026-12-26: 初回登録

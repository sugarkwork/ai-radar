---
name: "BIKINI"
genre: "3d-motion"
url: "https://github.com/blueish0930/BIKINI"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はBlenderの底層エンジンをゼロから書き直したと述べるが、READMEはBlenderの派生版として日次ビルドを追跡すると説明する。 投稿の「Blenderをゼロから書き直した」という説明はREADMEのBlender派生版という説明と異なる。60fpsの火炎シミュレーション、Blender・Houdiniを上回る性能、キャッシュ不要という主張は添付READMEでは確認できない。ライセンスの詳細はCOPYING.md参照とされているが、内容は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "blueish0930/BIKINI"
stars: 28
forks: 1
open_issues: 2
size_kb: 842976
language: "C++"
created: "2026-09-30"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 31
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nebysse/status/2134926063117693159"]
fetched_at: "2026-12-22T13:37:19.789638+00:00"
---

# BIKINI

## 出来ること

- 作者の説明では、GPUベースのテクスチャ編集、タスクのノード化、流体・煙・火炎のシミュレーション、NURBS・B-Repモデリング、リギング、VEX Wrangleなどを利用できる。

## 目的・背景

- Blenderの日次ビルドを追跡し、ノードを使った制作や処理の構築を拡張する派生版。

## 依存関係

- READMEによるとRelease.zipには実行用の第三者ライブラリが同梱される。ソースビルド用の依存ライブラリは別のBuild Dependenciesリリースから取得する。

## 実行条件

- 配布物にはblender.exe、5.4/実行時データ、lib/windows_x64などが含まれると記載されている。GPU要件や対応OSの全範囲は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesで最新のDaily Buildを開く。
2. Release.zipを取得してローカルに展開する。
3. ディレクトリ構成を維持してblender.exeを起動する。
4. 作例を使う場合はBIKINI.Demo.Files.zipを展開し、BIKINIから.blendを開く。

## 変更履歴

- 2026-12-22: 初回登録

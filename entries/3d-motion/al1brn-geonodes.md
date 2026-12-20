---
name: "geonodes"
genre: "3d-motion"
url: "https://github.com/al1brn/geonodes"
repo: "al1brn/geonodes"
license: "unknown"
stars: 164
language: "Python"
created: "2022-05-22"
updated: "2026-12-01"
forks: 16
open_issues: 8
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 25
size_kb: 319344
archived: false
flags: ["unverified"]
risk_notes: "投稿の「Claude Codeで3Dモデル制作工程を自動化する」という主張は、このリポジトリのREADMEでは確認できない。READMEが説明する対象はBlender Geometry NodesのPython構築API。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/0xKense1/status/2134300535754805653"]
fetched_at: "2026-12-20T07:28:58.801270+00:00"
---

# geonodes

## 出来ること

- BlenderのGeometry NodesおよびShadersをPythonスクリプトから構築するAPI。ノードツリーの構築に加えて、Modifiers、Groups、Tools、Panels、LayoutsをサポートするとREADMEに記載されている。

## 目的・背景

- Geometry Nodesのノードツリーが複雑になると理解・保守が難しくなり、複雑な式の構築やデバッグも難しいという課題に対し、Blender Geometry Nodesの機能を保ちながらPythonでノードツリーを作成することを目的としている。

## 依存関係

- READMEに明示された依存関係の記載なし。

## 実行条件

- READMEによると、現行ガイドはBlender 5.3で確認されており、読み込むAPIは実行中のBlenderの正確なバージョンに一致する必要がある。Blenderのメジャー・マイナー版ごとに対応APIパッケージがあり、該当パッケージがない場合は別バージョンへのフォールバックなしでエラーになる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では `from geonodes import *` で読み込み、`@modifier('Hello World')` を付けた関数内で `Mesh.Grid(...)` からグリッドを作り、Geometry Nodes演算で位置を変形し、関数末尾で `.out()` を呼ぶ。最後に `hello_world.build()` を実行してノードを構築する。

## 変更履歴

- 2026-12-20: 初回登録

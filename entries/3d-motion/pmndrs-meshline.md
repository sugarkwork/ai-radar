---
name: "MeshLine"
genre: "3d-motion"
url: "https://github.com/pmndrs/meshline"
repo: "pmndrs/meshline"
license: "MIT"
stars: 385
language: "TypeScript"
created: "2021-05-17"
updated: "2024-06-03"
forks: 34
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6782
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/0xnoonez/status/2119394796741546311"]
fetched_at: "2026-11-23T06:16:26.422677+00:00"
---

# MeshLine

> 出典の確認日時: 2026-11-23 06:15 UTC ～ 2026-11-23 06:16 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- THREE.Lineの代替として、ビルボード状の三角形ストリップを使った線メッシュを作成できます。点列を渡して線を描画し、点ごとの幅、色、テクスチャ、透明度、破線などを設定できます。必要に応じてraycastを割り当てられ、react-three-fiberで宣言的にも利用できます。

## 目的・背景

- READMEでは、GL_LINEを使うTHREE.Lineの代わりに三角形ストリップで線を描くライブラリとして説明されています。

## 依存関係

- READMEの基本例はthree.jsのTHREE.Meshを利用します。react-three-fiberで宣言的に使う場合は@react-three/fiberを利用します。

## 実行条件

- READMEにはNode.jsなどのバージョン要件や対応環境の指定はありません。MeshLineMaterialのresolutionにはcanvasサイズを表すTHREE.Vector2が必須と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install meshline`で導入し、`MeshLineGeometry`に`setPoints(...)`で点列を設定します。`MeshLineMaterial`を作成してgeometryとともに`THREE.Mesh`へ渡し、sceneに追加します。点列にはFloat32Array、THREE.BufferGeometry、Vector2/Vector3や数値配列を指定できます。

## 変更履歴

- 2026-12-05: 初回登録

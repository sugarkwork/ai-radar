---
name: "Open BIM Components"
genre: "other"
url: "https://github.com/ThatOpen/engine_components"
repo: "ThatOpen/engine_components"
license: "MIT"
stars: 796
language: "TypeScript"
created: "2022-07-01"
updated: "2026-12-21"
forks: 237
open_issues: 28
commits_30d: 80
commit_cadence: "daily"
commits_90d: 100
size_kb: 264234
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/dextune/status/2125227946399142064"]
fetched_at: "2026-12-28T03:06:20.119645+00:00"
---

# Open BIM Components

## 出来ること

- Three.jsを基盤にしたBIMツール群。ブラウザー向け3D BIMアプリに、後処理、寸法表示、平面図ナビゲーション、DXF出力などの機能を組み込めます。

## 目的・背景

- ブラウザーで動く3D BIMアプリを構築するための、あらかじめ用意された機能を提供します。

## 依存関係

- Three.jsおよびその他のライブラリを基盤とします。効果的に使うにはThree.js APIへの習熟が必要です。

## 実行条件

- `@thatopen/components`はブラウザーとNode.jsの両方に対応。`@thatopen/components-front`はブラウザー専用機能を含みます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Three.jsと`@thatopen/components`を読み込み、`Components`から`Worlds`を取得してWorldを作成します。Scene、Renderer、Cameraを設定して`components.init()`を呼び出し、Three.jsのgeometryとmaterialから作ったオブジェクトをシーンに追加します。READMEの例では、その後`world.scene.setup()`を呼び、カメラの視点を設定しています。

## 変更履歴

- 2026-12-28: 初回登録

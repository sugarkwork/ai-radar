---
name: "heerich.js"
genre: "3d-motion"
url: "https://github.com/meodai/heerich"
repo: "meodai/heerich"
license: "MIT"
stars: 644
language: "JavaScript"
created: "2026-03-28"
updated: "2026-11-07"
forks: 19
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 47
size_kb: 1441
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125220395456561600"]
fetched_at: "2026-12-28T02:51:48.243698+00:00"
---

# heerich.js

## 出来ること

- 3DボクセルシーンをSVGポリゴンとして描画するJavaScriptエンジン。形状の追加・削除や、union／subtract／intersect／excludeの演算に対応する。面ごとのCSSスタイル設定、DOMイベントの取り付け、oblique／perspective／orthographic／isometric投影をREADMEで説明している。出力はSVGで、READMEはFigmaやIllustratorへの書き出しにも言及している。

## 目的・背景

- READMEによると、面を通常のSVGポリゴンとして出力し、CSSやDOMから扱えるようにする設計。READMEは、GPU方式より速度が遅く、数十万面のシーンやリアルタイム3D、ライティング、テクスチャには向かないと説明し、大規模用途にはThree.jsやWebGLを案内している。

## 依存関係

- READMEの導入例は `npm install heerich` と `import { Heerich } from 'heerich'`。UMD版をscriptタグで使う方法も記載されている。

## 実行条件

- READMEにはブラウザーのDOMへSVG文字列を設定する例がある。特定のOSやNode.jsの対応版・最低要件は、確認できたREADME本文には記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install heerich` で導入する。2. `import { Heerich } from 'heerich'` で読み込む。3. `new Heerich({ tile: 40, camera: { type: 'oblique', angle: 45, distance: 15 } })` で初期化する。4. `applyGeometry()` で形状を追加し、必要なら `removeGeometry()` で削る。5. `document.body.innerHTML = h.toSVG()` のようにSVGを出力する。これらはREADME掲載の手順で、独立した実機検証は行っていない。

## 変更履歴

- 2026-12-28: 初回登録

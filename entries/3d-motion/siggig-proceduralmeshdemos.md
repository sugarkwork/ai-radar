---
name: "ProceduralMeshDemos"
genre: "3d-motion"
url: "https://github.com/SiggiG/ProceduralMeshDemos"
repo: "SiggiG/ProceduralMeshDemos"
license: "MIT"
stars: 367
language: "C++"
created: "2016-05-20"
updated: "2026-10-20"
forks: 73
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 4624
archived: false
flags: ["unverified"]
risk_notes: "READMEではUnreal Engine 5.8、Shader Model 6 (DX12)への更新を記載。既知の制限として、一部例の接線がUV方向と合わず、法線マップで回転・反転して見える場合がある。複製時に大きなメッシュデータがクリップボードへ入る問題や、一部の継ぎ目・折れも記載されている。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2136084491370406337"]
fetched_at: "2026-12-24T22:00:21.784983+00:00"
---

# ProceduralMeshDemos

## 出来ること

- Unreal Engine向けにC++で手続き的にメッシュを生成する例を収録。シンプルな立方体・円柱、UV球・icosphere・正規化キューブ方式の球、円柱ストリップ、Sierpinski系フラクタル、Menger spongeなどがある。頂点・三角形・UV・法線・接線の基本説明も掲載。

## 目的・背景

- Unreal Engineでコードから形状を生成する例を提供し、単純な形状からフラクタルアルゴリズムによる形状まで段階的に学べるようにすることが目的。作者はコードを読みやすくし、各手順を説明する方針をREADMEに記載している。

## 依存関係

- Unreal Engine標準のProceduralMeshComponentを使用。READMEのUE 5.8更新記載ではShader Model 6 (DX12)を使用。追加の依存関係は添付READMEに明記なし。

## 実行条件

- README記載の更新対象はUnreal Engine 5.8、Shader Model 6 (DX12)。5.8では.slnxソリューションが生成され、必要なVisual Studioコンポーネントは.vsconfigに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEには各例の概要と形状生成の考え方が記載されている。具体的なビルド・起動手順は添付READMEの範囲では確認できない。

## 変更履歴

- 2026-12-24: 初回登録

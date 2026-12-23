---
name: "hybrid-voxel-sprite"
genre: "3d-motion"
url: "https://github.com/yskim3271/hybrid-voxel-sprite"
flags: ["unverified"]
risk_notes: "READMEに記載された機能・QA結果は作者の説明です。このレビューでは実用性と再現性を独立確認していません。"
repo: "yskim3271/hybrid-voxel-sprite"
stars: 40
forks: 7
open_issues: 0
size_kb: 35339
language: "JavaScript"
created: "2026-11-25"
updated: "2026-11-28"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135594997978460225"]
fetched_at: "2026-12-23T20:21:03.735911+00:00"
---

# hybrid-voxel-sprite

## 出来ること

- 公式READMEによると、コーディングエージェント向けのスキルとして、パーツごとのボクセル素材を使うアニメーション可能な3Dピクセルアートを作成するためのレシピを提供します。READMEはWebGL2 / Three.js、Godot 4、Unity 6 URP、Blender 5向けのアダプターを挙げています。これらの機能説明とQA結果は作者による記述です。

## 目的・背景

- 2Dスプライトの見た目を保ちながら、3Dボリュームを使ったキャラクターや乗り物、より大規模な構造物を扱うことを目的とする、とREADMEは説明しています。

## 依存関係

- READMEはSVOX asset CLIについて「standard-library-only」と説明しています。ほかのアダプターや実行時依存関係の詳細は、今回確認できたREADME本文からは確定できません。

## 実行条件

- READMEに記載された導入例は `npx skills add yskim3271/hybrid-voxel-sprite` です。手動導入では `skills/hybrid-voxel-sprite/` を利用するエージェントのskillsフォルダーへコピーする方法も案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add yskim3271/hybrid-voxel-sprite` を実行します。2. 利用するエージェントで、たとえば「Use hybrid-voxel-sprite to build a Three.js voxel cat with spring ears and pass the 4 QA gates.」のように依頼します。これはREADMEに掲載された手順であり、このレビューでは実行していません。

## 変更履歴

- 2026-12-23: 初回登録

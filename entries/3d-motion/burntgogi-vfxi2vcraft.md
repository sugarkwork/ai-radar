---
name: "VFXI2VCraft"
genre: "3d-motion"
url: "https://github.com/Burntgogi/VFXI2VCraft"
repo: "Burntgogi/VFXI2VCraft"
license: "unknown"
stars: 6
language: "JavaScript"
created: "2026-12-21"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 6626
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2137561827185991710"]
fetched_at: "2026-12-28T22:30:04.488356+00:00"
---

# VFXI2VCraft

## 出来ること

- キー入力とI2Vモーション参照からThree.js用GLSLシェーダーエフェクトを作成し、`cast()`ランタイムで再生する構成をREADMEが説明している。エフェクトは明示的なseedと絶対時刻で評価され、LOD 0〜3を切り替える。READMEはGPUバッファを再確保せずに切り替えると述べている。

## 目的・背景

- ゲーム向けのホスト非依存Three.js WebGL 2 VFXランタイムと、実GPUでの検証ワークフローを提供するプロジェクト。

## 依存関係

- READMEではThree.js `^0.182.0`をpeer dependencyとしている。

## 実行条件

- README記載のホスト統合条件はWebGL 2と標準WebGL深度バッファ。対数深度バッファとreversed depth bufferは、`createHostEffect()`および`createStage()`がアタッチ前に拒否すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では`createHostEffect(createEffect, { scene, renderer, seed: 1729, lod: 0, colorSpace: "srgb" })`でエフェクトを作成し、`fx.sample(0.84, { camera, casterTip, target, victims, hitboxRadius: 1.93 })`で時刻と入力を渡してサンプルし、終了時に`fx.dispose()`を呼ぶ。インストール例は`npm install github:Burntgogi/VFXI2VCraft`。

## 変更履歴

- 2026-12-28: 初回登録

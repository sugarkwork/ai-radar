---
name: "@xprite/phase"
genre: "other"
url: "https://github.com/rhinoc/xprite-phase"
repo: "rhinoc/xprite-phase"
license: "MIT"
stars: 83
language: "TypeScript"
created: "2026-11-29"
updated: "2026-11-29"
forks: 6
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 8133
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132505909817680002"]
fetched_at: "2026-12-26T15:08:05.736798+00:00"
---

# @xprite/phase

## 出来ること

- ピクセルアート画像や複数レイヤーの画像に、雪・雨・落ち葉・砂・火山灰・苔・石化・燃焼消散などの段階的な変化を適用するライブラリ。READMEでは、2.5D形状情報、パレットを保つリライティング、表面に衝突する粒子、レイヤー間の連携、WebGL2再生用のRGBA8 phase map生成を説明している。機能や効果はREADMEの説明に基づき、独立した動作検証はしていない。

## 目的・背景

- Xpriteピクセルエディター向けに開発され、ブラウザーおよびNode.jsで利用できるとREADMEに記載。Godot 4向けシェーダーも同梱すると説明されている。

## 依存関係

- READMEが明記する基盤ライブラリは `@xprite/lighter`。その他の依存関係は、提示されたREADMEの範囲から確認できない。

## 実行条件

- READMEではブラウザーとNode.jsで動作すると記載。WebGL2レンダラーは `@xprite/phase/webgl` 経由で利用し、Godot 4向けcanvas shaderが `shaders/godot/` にある。必要なバージョンや追加の実行条件は提示範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install @xprite/phase` で導入する。TypeScriptから `createScenePhaseBaker` に画像レイヤーと役割・重なり順を渡し、`baker.bake({ preset, windAngle, ... })` でマップを作成、`evaluateSceneFrame(baked, { stage, frontProgress, time, ... })` でフレームを評価する。単一画像には `bakeScenePhase` と `evaluateSceneFrame` を使う。これらはREADME記載の手順で、実用・再現性は未確認。

## 変更履歴

- 2026-12-26: 初回登録

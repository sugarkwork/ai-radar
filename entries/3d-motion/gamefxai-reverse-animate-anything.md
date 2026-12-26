---
name: "Reverse Animate Anything"
genre: "3d-motion"
url: "https://github.com/GameFXAI/reverse-animate-anything"
repo: "GameFXAI/reverse-animate-anything"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEに記載された機能・性能は作者の説明であり、独立した実機検証は未確認。READMEによると、クリップ内のランドマークは1組のワイバーン用ソースリグとAI生成ターゲットメッシュで調整されており、新しいメッシュでは転送前にランドマークとレストポーズを確認する必要がある。"
stars: 114
forks: 15
open_issues: 0
size_kb: 241
language: "JavaScript"
created: "2026-12-11"
updated: "2026-12-17"
archived: false
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132612851642827213"]
fetched_at: "2026-12-26T12:41:34.162804+00:00"
---

# Reverse Animate Anything

## 出来ること

- リグ付きキャラクターまたはクリーチャーのアニメーションクリップを別の3Dモデルへ転送するエンジンとCLIツール。READMEには、対応するヒューマノイドのプリセット検出、カスタムスケルトン再構築、足IK、アニメーション付きGLB出力が記載されています。動画から動きを追跡してフレームレビューを作る実験的ワークフローも案内されています。これらはREADMEにある作者の説明です。

## 目的・背景

- READMEでは、利用者がリグ付きのソース素材とアニメーションクリップ、ターゲットメッシュを用意する前提です。キャラクター素材、クリップ、テクスチャはリポジトリに含まれません。

## 依存関係

- README記載の依存関係はNode.js（ES modules対応、Node 22で開発）とthree@0.186.1です。インストール手順は `npm install`。MCPサーバーは依存関係なしで起動できるとREADMEに記載されています。

## 実行条件

- 入力はソースリグGLB、ソースクリップ、ターゲットメッシュGLBです。ソースリグはBiped命名規則、ターゲットは5種のヒューマノイドプリセット、対応クリーチャーリグ、またはTripo “Other”自動リグを想定。CLI入力パスは環境変数で指定でき、クリーチャーリグ転送の例は `node tools/transfer_dragon_rig.mjs assets/target/target-raw.glb assets/target/target-direct-rig.glb assets/source-creature/model.glb` です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、Node.js環境で `npm install` を実行して依存関係を導入します。単一クリップの検証とGLB出力例は `node tools/retarget_verify.mjs --clip Run --mode moving --fps 30 --out tools/exports/retarget/Target-Run.glb`。実行に使う素材やリグがREADMEの入力契約に合っていることを確認してください。

## 変更履歴

- 2026-12-26: 初回登録

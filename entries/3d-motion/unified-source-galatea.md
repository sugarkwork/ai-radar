---
name: "Galatea"
genre: "3d-motion"
url: "https://github.com/Unified-Source/Galatea"
repo: "Unified-Source/Galatea"
license: "MIT"
stars: 11
language: "Python"
created: "2026-12-26"
updated: "2026-12-29"
forks: 5
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 9210
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2137790724951421039"]
fetched_at: "2027-01-01T03:30:33.741012+00:00"
---

# Galatea

## 出来ること

- 公式READMEによると、同一人物の正面・斜め・側面の3枚の肖像から頭部を作り、形状確認後に肌や目などを加えてGLBとして出力します。既存モデルの表面に凹凸・陰影・粗さ・金属感を加える機能、GLBのテクスチャマップの状態を検査する機能、画像から小物・建物・クリーチャーを作る手順、二足クリーチャーの待機・歩行用スケルトンも記載されています。これらはREADMEで作者が説明する機能です。

## 目的・背景

- Claude Codeからローカルで3Dゲーム素材を作成・準備するためのskillとして紹介されています。READMEには、頭部の形状確認を挟んでから肌を適用する流れや、出力をGodotで表示した例が記載されています。

## 依存関係

- README記載の導入要件はClaude Code、Python 3.11以降、Blender 4.2以降です。小物・建物・クリーチャー生成ではPixal3DとTRELLIS.2を使用し、NVIDIA GPUが必要と説明されています。頭部の追加工程は最良の形状に約17 GBのGPUメモリを推奨し、GPUがない場合はグレー形状を維持すると記載されています。

## 実行条件

- READMEによると、Claude Code上でマーケットプレイスを追加しskillをインストールした後、新しいセッションを開始して依頼します。GPUなしでも一部機能を使えると説明されています。小物等の画像生成工程はローカルのNVIDIA GPUで実行すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin marketplace add Unified-Source/Galatea` と `/plugin install galatea@galatea` を実行して新しいセッションを開始し、`Set up Galatea.` と依頼します。頭部作成は同一人物の正面・斜め・側面の画像を指定し、提示されるグレー形状を確認してから次の工程へ進みます。詳細な導入・更新・削除手順はREADMEからリンクされた `docs/INSTALL.md` にあると記載されています。

## 変更履歴

- 2027-01-01: 初回登録

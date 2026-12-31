---
name: "Photorealistic Materials"
genre: "coding-agent"
url: "https://github.com/cbevss/claude-photorealistic-materials"
repo: "cbevss/claude-photorealistic-materials"
license: "MIT"
stars: 9
language: "Python"
created: "2026-12-22"
updated: "2026-12-22"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 304
archived: false
flags: ["unverified"]
risk_notes: "レンダラー挙動の測定値と互換性の検証状況はリポジトリ作者の記述に基づく。独立した再現確認はしていない。READMEではEEVEEは未テスト、Blender 4.2 LTS〜5.2とThree.js WebGPU等は概念上の対応としている。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138507946187276372"]
fetched_at: "2026-12-31T08:33:12.613543+00:00"
---

# Photorealistic Materials

## 出来ること

- Claude Code向けのマテリアル作成スキル。READMEによると、物理的に妥当な値に基づくPrincipled BSDFノードの作成、実寸スケールの汚れ・粒子・ブラシ線を含むプリセット作成、テクスチャマップの判別と色空間設定、BlenderとglTF間の異なる定義の変換、glTFエクスポート後の値の補正、Three.jsのMeshPhysicalMaterial用パラメーター提示を扱う。

## 目的・背景

- クローズアップに耐える製品マテリアルのルック開発、テクスチャセットの確認、BlenderからGLBへ書き出した際の見た目の差の調査、Web上のThree.js表示とのマテリアル調整を想定している。READMEにはCyclesとThree.jsの作例があり、Three.js側では接触影・遮蔽がなく、すりガラス表現も平坦になる例を説明している。

## 依存関係

- ガイダンスの利用にはClaude Codeが必要。README記載のCLI経由インストールにはNode.js 22.20以上が必要。スクリプトは用途によりPython 3.10以上、numpy 2、Pillow 10.1以上、Blender 5.3、Node.js、Three.js例のnpm依存関係、Chrome（またはBROWSER_CHANNEL=msedge）が必要。

## 実行条件

- READMEではBlender 5.3.1のCycles CPU、Blender glTF exporter 5.3.1、Three.js 0.188.0のWebGLRenderer、Python 3.13をテスト済みとしている。EEVEEは文書化されているが未テスト。Blender 4.2 LTS〜5.2、Three.js WebGPU・TSL、ゲームエンジン、GPUレンダリングは概念上の対応とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで全プロジェクト共通に導入する場合は、`npx skills add cbevss/claude-photorealistic-materials --agent claude-code --global --yes`を実行する。特定プロジェクトだけならプロジェクトルートで`npx skills add cbevss/claude-photorealistic-materials --agent claude-code --yes`を実行。新しいClaude Codeセッションを開始するか`/reload-skills`を実行し、`/photorealistic-materials`で呼び出す。

## 変更履歴

- 2026-12-31: 初回登録

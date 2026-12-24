---
name: "Particle Studio"
genre: "3d-motion"
url: "https://github.com/TheIrumStudio/particle-studio"
repo: "TheIrumStudio/particle-studio"
license: "unknown"
stars: 3
language: "JavaScript"
created: "2026-12-17"
updated: "2026-12-18"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 13576
archived: false
flags: ["unverified"]
risk_notes: "READMEには「Noncommercial license」とある一方、取得済みのリポジトリ情報ではライセンスが特定できない。利用条件の詳細は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/CY160909/status/2133814008973078730"]
fetched_at: "2026-12-24T08:34:43.169706+00:00"
---

# Particle Studio

## 出来ること

- READMEによると、GLBの三角形表面をサンプリングして粒子座標に変換し、Three.jsのWebGL 2・GLSLによる粒子ギャラリーで表示できる。作品の回転、停止、再生や、シーン間のモーフィングを閲覧できる。VFX用の独立HTMLプレイヤーも用意されている。

## 目的・背景

- 粒子彫刻ギャラリーとVFXスタディを、ローカルで閲覧・改変したり、対応するコーディングエージェントのSkillとして利用したりするためのリポジトリ。READMEには静的GLBをギャラリーの5番目の作品に差し替える手順もある。

## 依存関係

- ローカル開発にはNode.js 22とnpmが必要。ギャラリーはWebGL 2を使用する。VFXプレイヤーはWebGL 2とブラウザーのgzip展開機能を必要とする。ネイティブ動画書き出しは任意で、macOS、clang++、OpenGL、FFmpegが必要とREADMEに記載されている。

## 実行条件

- README記載の基本手順は `git clone https://github.com/TheIrumStudio/particle-studio.git`、`cd particle-studio`、`npm ci`、`npm start`。ギャラリーはアカウント、APIキー、AIツールなしでも利用できる。独自モデルは静的・非テクスチャのGLBを指定パスに置いて再起動する。リンク資源、スキン、アニメーション、インスタンシングのない非圧縮メッシュを使うよう記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22とnpmを用意し、リポジトリをcloneする。2. `npm ci` の後に `npm start` を実行してローカルサイトを開く。3. 独自モデルを使う場合は、静的・非テクスチャのGLBを `skills/particle-studio-site/assets/site/model.glb` に置き、サーバーを止めて再度 `npm start` を実行する。READMEでは、ビルド時に三角形表面をサンプリングし、座標を888,000バイトのバッファに格納すると説明している。

## 変更履歴

- 2026-12-24: 初回登録

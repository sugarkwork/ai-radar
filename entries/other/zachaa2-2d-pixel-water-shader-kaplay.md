---
name: "2D Pixel Water Shader Kaplay"
genre: "other"
url: "https://github.com/zachaa2/2d-pixel-water-shader-kaplay"
repo: "zachaa2/2d-pixel-water-shader-kaplay"
stars: 0
forks: 0
open_issues: 0
size_kb: 35804
language: "GLSL"
created: "2026-12-18"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 9
commits_90d: 9
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/dextune/status/2134740624100450805"]
fetched_at: "2026-12-20T22:10:54.506740+00:00"
---

# 2D Pixel Water Shader Kaplay

## 出来ること

- Kaplay v4000のブラウザー描画向けに、ピクセル調の水シェーダーを利用できる。コースティクス2枚とノイズ4枚を同梱。簡略化されており、元のシェーダーの岸辺・泡の効果は含まれない。

## 目的・背景

- Jess Hammer（jess::codes）のGodot用シェーダーをKaplay向けに移植したもの。元のシェーダー設計、コースティクステクスチャ、ノイズ設定を利用している。

## 依存関係

- プロジェクトの依存関係はnpm installで導入する。通常の実行にGodotは不要。ノイズテクスチャを再生成する場合はGodot、Git、元のGodotプロジェクトを使用する。

## 実行条件

- Kaplay v4000とVite開発サーバーを使用する構成。READMEでは作者がGodot 4.8で指定コミットからノイズ画像を生成したと報告している。Godotは再生成時にPATHから実行できる必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `npm install` を実行し、続いて `npm run dev` でVite開発サーバーを起動する。

## 変更履歴

- 2026-12-20: 初回登録

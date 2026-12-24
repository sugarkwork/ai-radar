---
name: "PolyPix64"
genre: "video-gen"
url: "https://github.com/ilyassyaf/polypix64"
repo: "ilyassyaf/polypix64"
flags: ["unverified"]
risk_notes: "提供されたREADME本文はFeatures節の途中で終わっており、元投稿にあるAseprite、Godot SpriteFrames、Phaser JSONへのエクスポート機能を確認できない。これらの対応状況は不明。"
stars: 6
forks: 1
open_issues: 0
size_kb: 10487
language: "Rust"
created: "2026-12-05"
updated: "2026-12-12"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2136129774410170505"]
fetched_at: "2026-12-24T21:48:49.939171+00:00"
---

# PolyPix64

## 出来ること

- READMEによると、ピクセルアートのスプライトやゲーム素材を生成するRust製Studio・CLI・MCPサーバー。Wan 2.2を使った動画アニメーション機能が記載され、ゲーム素材をgame.yamlにまとめてビルドできる。元投稿が述べるフレーム選択・タイミング編集や各種エンジン向けエクスポートは、提供されたREADME本文では確認できない。

## 目的・背景

- READMEは、ゲーム用のキャラクター、スプライト、タイル、VFX、SFXをまとめて制作し、アニメーションフレームに効果音やエフェクトを関連付ける用途を説明している。

## 依存関係

- READMEでは、ローカルComfyUIまたはCloud BYOKバックエンドに対応すると説明。Managed ComfyUIモードを使う場合を除き、Pythonランタイムは不要と記載されている。

## 実行条件

- READMEにはWindows、macOS、Linux向けの配布物が記載されている。Windows版はポータブル実行ファイル、macOS版はarm64/x86_64、Linux版はx86_64のアーカイブ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、game.yamlにゲーム設定、素材のprompt、アニメーションイベント、VFX、SFXを記述し、`polypix64 build`でビルドする。StudioのBuild gameまたはMCPのbuild_gameツールを使う方法も記載されている。

## 変更履歴

- 2026-12-24: 初回登録

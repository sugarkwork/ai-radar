---
name: "Scalable Vector Shapes 2D"
genre: "other"
url: "https://github.com/Teaching-myself-Godot/ez-curved-lines-2d"
repo: "Teaching-myself-Godot/ez-curved-lines-2d"
license: "MIT"
stars: 198
language: "GDScript"
created: "2025-03-25"
updated: "2026-12-23"
forks: 13
open_issues: 39
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 60833
archived: false
flags: ["unverified"]
risk_notes: "SVGは仕様全体ではなく一部のみ対応とREADMEに記載。X投稿にあるSkeleton2Dへの点の割り当てやスプライトフレームへのベイクについては、提示されたREADME本文から手順・条件を確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123680242254442588"]
fetched_at: "2026-12-25T11:55:29.236619+00:00"
---

# Scalable Vector Shapes 2D

## 出来ること

- Godot 4用プラグイン。READMEによると、専用Path Editorで継ぎ目のないベクター形状を描画し、AnimationPlayerのプロパティトラックで曲線をキーフレームアニメーションできる。また、SVGをラスタ画像ではなくベクター形状としてインポートできる。

## 目的・背景

- Godot内でベクター形状を編集し、曲線の形状アニメーションに利用するためのプラグイン。READMEでは、旧DrawablePath2DノードからScalableVectorShape2Dへ移行したことも説明されている。

## 依存関係

- 提示されたREADMEには外部依存関係の記載なし。

## 実行条件

- READMEに記載された対象はGodot 4。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明では、Path Editorで形状を描くかSVGをインポートし、AnimationPlayerのプロパティトラックに曲線のキーフレームを設定してアニメーションする。SVGインポートはSVG仕様の一部に限られる。

## 変更履歴

- 2026-12-25: 初回登録

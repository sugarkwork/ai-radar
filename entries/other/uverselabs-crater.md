---
name: "Crater"
genre: "other"
url: "https://github.com/UverseLabs/crater"
repo: "UverseLabs/crater"
license: "MIT"
language: "Rust"
created: "2026-12-22"
updated: "2026-12-28"
forks: 10
open_issues: 0
commits_30d: 45
commit_cadence: "daily"
commits_90d: 45
size_kb: 57449
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク値と機能説明はリポジトリREADMEの記載。投稿文の性能・機能主張を独立に検証したものではない。"
stars: 84
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/hsianghui/status/2137225682279362746"]
fetched_at: "2026-12-28T03:46:23.834283+00:00"
---

# Crater

## 出来ること

- 三角形メッシュのブーリアン演算（union、difference、intersection）、クエリ（レイ、最近傍点、符号付き距離、衝突ペア等）、修復・クリーンアップ、平滑化、細分化、簡略化、リメッシュ、スライス、レベルセット、ICP等を提供するとREADMEに記載。OBJ、PLY、STLおよび独自のチェックサム付きバイナリ形式を扱う。

## 目的・背景

- ゲームやゲームエンジン、CAD、3Dプリント、シミュレーション向けのメッシュ処理ライブラリとして紹介されている。対象は三角形メッシュで、曲面CAD（STEP、NURBS）は対象外とREADMEが説明している。

## 依存関係

- RustライブラリはRust 1.93以降が必要。GPU機能は既定で有効で、CPU専用ビルドでは既定のgpu featureを無効にする。JavaScript向けにnpmパッケージ @uverse.dev/crater があり、three.jsヘルパーを提供する。

## 実行条件

- CPUモードはGPU不要。GPUモードはwgpu経由でMetal、Vulkan、DirectX 12を利用し、ブラウザーではWebGPUに対応するとREADMEに記載。WebAssemblyによるブラウザー利用も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rustでは `cargo add crater-mesh` で追加し、`crater::{BooleanOperation, BooleanRequest, Engine, primitives}` を使って `Engine::default()` と `BooleanRequest` を用意し、`engine.boolean(&body, &tool, request)?` でメッシュのブーリアン演算を実行する。JavaScript/three.jsでは `npm install @uverse.dev/crater` の後、`import { subtract } from '@uverse.dev/crater/three'` として `await subtract(wall, door)` を呼ぶ。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "Shaders"
genre: "3d-motion"
url: "https://github.com/shader-effects-inc/shaders"
repo: "shader-effects-inc/shaders"
stars: 6218
forks: 304
open_issues: 1
size_kb: 9296
language: "TypeScript"
created: "2026-09-29"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 18
commits_90d: 46
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/aifindr/status/2122813962437927054"]
fetched_at: "2026-12-23T07:46:33.854622+00:00"
---

# Shaders

## 出来ること

- READMEによると、200以上のWebGPUコンポーネントを重ね、マスクや合成でエフェクトを作成できる。React、Vue、Svelte、Solid、JavaScript向けの利用方法がある。

## 目的・背景

- Web向けのグラデーション、ノイズ、ガラス、光、遷移、カーソル演出などをコードで組み立てるためのライブラリ。作者は別製品のデスクトップアプリとMCPを使った設計手順も説明している。

## 依存関係

- 直接利用する場合はnpmパッケージ `shaders` を導入する。フレームワークを使わない場合は `shaders/js` の `createShader` を利用する。

## 実行条件

- 閲覧者のブラウザーにWebGPU対応が必要。READMEによると非対応時はキャンバスが透明になる。エンジンとコンポーネントはMIT。デスクトップアプリの利用にはアカウントが必要で、アプリとProライブラリには別の利用規約が適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install shaders` を実行し、`shaders/react` などから `Shader` と必要なコンポーネントを読み込む。READMEの例では `<Shader>` 内に `<LinearGradient colorA="#0f172a" colorB="#7c3aed" />` と `<CursorTrail />` を配置する。アプリ経由で設計する場合はアプリを導入後、`npx shaders mcp` でエージェントを接続する。

## 変更履歴

- 2026-12-23: 初回登録

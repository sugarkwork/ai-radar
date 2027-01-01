---
name: "OpenVFX"
genre: "3d-motion"
url: "https://github.com/open-era/OpenVFX"
repo: "open-era/OpenVFX"
license: "Zlib"
stars: 21
language: "TypeScript"
created: "2026-12-13"
updated: "2026-12-30"
forks: 8
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 187947
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RealMarvelX/status/2138997778479001999"]
fetched_at: "2027-01-01T22:25:58.050588+00:00"
---

# OpenVFX

## 出来ること

- READMEによると、爆発、ポータル、雷、回復、天候などのゲーム視覚効果を検索し、ゲームに組み込めるコードを得られる。Three.js、Phaser、PixiJS、Canvas 2D、WebGL2に対応すると記載されている。UnityやGodotではスプライトシートとして利用する案内がある。

## 目的・背景

- READMEでは、効果ごとの大量のパーティクルやシェーダーコードを個別に書く代わりに、効果をゲーム内の一行呼び出しで利用することを目的として説明している。これはリポジトリ作者の説明であり、独立した比較検証ではない。

## 依存関係

- READMEの手動例では、HTMLのCanvasにOpenVFXのスクリプトを読み込み、`OpenVFX.mountCanvas`で初期化している。AIエージェント向けMCPサーバーの追加例も掲載されている。

## 実行条件

- READMEの手動例は`index.html`にコードを保存してブラウザーで開く手順。Canvas 2D、WebGL2、Three.js、Phaser、PixiJSの各利用方法が記載されている。UnityとGodotはスプライトシート利用として案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動例に従い、Canvas要素とOpenVFXのbundle.jsをHTMLに置き、`OpenVFX.mountCanvas(...)`で初期化してから`host.vfx.play(...)`を呼び出す。READMEにはAIコーディングエージェントに指示文を渡す導入例や、MCPサーバーの追加例もある。

## 変更履歴

- 2027-01-01: 初回登録

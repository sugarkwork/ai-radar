---
name: "Liquid DOM"
genre: "other"
url: "https://github.com/AndrewPrifer/liquid-dom"
repo: "AndrewPrifer/liquid-dom"
license: "MIT"
stars: 2636
language: "TypeScript"
created: "2026-04-18"
updated: "2026-09-06"
forks: 131
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9745
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/RealMarvelX/status/2138483350406905985"]
fetched_at: "2026-12-31T13:07:03.145333+00:00"
---

# Liquid DOM

## 出来ること

- WebGPUによるliquid-glass描画を提供するモノレポ。Reactバインディング、Three.js統合、React Three Fiber統合、レンダラー非依存のレイアウトエンジンを含む。

## 目的・背景

- READMEでは、使うレンダラーや統合方法に応じて最低層または高水準のパッケージを選び、アプリにglass UIを組み込む用途として説明されている。

## 依存関係

- README記載のパッケージ構成は、`@liquid-dom/core`、`@liquid-dom/react`、`@liquid-dom/three`、`@liquid-dom/r3f`、`@liquid-dom/layout`。React連携にはReact 19、Three.js連携にはThreeのWebGPU rendererを使用する。パッケージごとのpeer dependenciesは各パッケージREADMEを参照するよう案内されている。

## 実行条件

- 描画には`navigator.gpu`を利用できるブラウザーが必要。DOM-backed `Html` の描画にはChromeのCanvas Draw Element flag（`chrome://flags/#canvas-draw-element`）も必要。Three.js連携ではWebGLRendererではなくThreeのWebGPU rendererを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 統合先に合うパッケージを選んでインストールする。例：`pnpm add @liquid-dom/core`、React向けは`pnpm add @liquid-dom/react react react-dom`。追加のpeer dependenciesを含む手順は各パッケージREADMEを参照する。

## 変更履歴

- 2026-12-31: 初回登録

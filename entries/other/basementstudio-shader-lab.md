---
name: "@basementstudio/shader-lab"
genre: "other"
url: "https://github.com/basementstudio/shader-lab"
repo: "basementstudio/shader-lab"
license: "Apache-2.0"
stars: 743
language: "TypeScript"
created: "2026-03-17"
updated: "2026-11-30"
forks: 67
open_issues: 5
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 33197
archived: false
flags: ["unverified"]
risk_notes: "元投稿はAIで文字にデザイン性を加えるオープンソースライブラリとして紹介していますが、READMEで確認できたのはShader Labエディターから出力したcomposition用のReactランタイムです。AI機能や文字デザイン機能との連携はREADMEでは確認できません。README記載の手順・機能は独立実測していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2136696777529295279"]
fetched_at: "2026-12-26T10:01:27.438964+00:00"
---

# @basementstudio/shader-lab

## 出来ること

- Shader Labエディターから出力したcompositionをReactで描画できる。compositionをThree.jsシーンのテクスチャとして利用したり、自分のシーンにエフェクトレイヤーをポストプロセスとして適用したりできる。READMEにはASCII、CRT、directional blur、dithering、halftone、pixelation、edge detect、displacement map、chromatic aberrationなどの対応レイヤーが列挙されている。

## 目的・背景

- Shader Lab compositionをアプリケーションに組み込むためのポータブルなReactランタイムとして説明されている。AIによる文字デザイン用途はREADMEから確認できない。

## 依存関係

- READMEのインストール例は `npm install @basementstudio/shader-lab three`。peer dependenciesとして `react`、`react-dom`、`three` が記載されている。

## 実行条件

- ブラウザーでWebGPUのサポートが必要。`ShaderLabComposition` とパッケージのhooksはクライアント側API。メディアレイヤーには `layer.asset.src` でアクセス可能なアセットURLが必要。ポストプロセスは、渡すシーンテクスチャと同じ `WebGPURenderer` で実行する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 依存パッケージをインストールし、クライアント側コンポーネントから `ShaderLabComposition` と `ShaderLabConfig` を読み込む。READMEの例のように `layers` と `timeline` を持つconfigを用意し、`<ShaderLabComposition config={config} />` を描画する。テクスチャ出力やポストプロセス用途では、READMEの `useShaderLab` の各例を参照する。

## 変更履歴

- 2026-12-26: 初回登録

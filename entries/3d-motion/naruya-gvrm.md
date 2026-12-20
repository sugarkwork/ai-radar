---
name: "gvrm"
genre: "3d-motion"
url: "https://github.com/naruya/gvrm"
flags: ["unverified"]
risk_notes: "READMEのフレームレート値は作者記載の測定結果で、独立検証はしていない。Unity・Unreal・Blender向けリーダーにはパッチが必要。Blender向けリーダーはGPL-3.0-or-laterで、リポジトリ全体のMIT表記とはライセンス範囲が異なる。"
repo: "naruya/gvrm"
stars: 62
forks: 3
open_issues: 0
size_kb: 3008
language: "TypeScript"
created: "2026-12-16"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/Machinedelusion/status/2134697083970191507"]
fetched_at: "2026-12-20T19:19:25.655759+00:00"
---

# gvrm

## 出来ること

- Gaussian splatで構成したアバターを、VRM 1.0の人型スケルトンに沿って動かすための`.gvrm`形式とリーダー群。READMEはMixamoの`.fbx`または`.vrma`モーションに対応すると説明している。three.js、Babylon.js、PlayCanvas、Unity、Unreal Engine、Blender、Omniverse Kit向けリーダーが掲載されている。

## 目的・背景

- `.gvrm`はglTF 2.0バイナリであり、VRM 1.0でもある形式として説明されている。スプラットは4つのジョイントとウェイトを使い、デュアルクォータニオンで移動する。身体メッシュや物理シミュレーションを含めず、モーションはアバターファイルの外部に置く設計。

## 依存関係

- リーダーごとに描画基盤が異なる。READMEではthree.jsはSpark、Babylon.jsとPlayCanvasは各エンジン、UnityはUnityGaussianSplattingとパッチ、Unreal EngineはStarLightGSとパッチ、Blenderは3DGS Renderとパッチ、Omniverse KitはRTXを使用すると記載。

## 実行条件

- READMEに記載された対応バージョンは、three.js 0.180以降、Babylon.js 9.37以降、PlayCanvas 2.24以降、Unity 6.3、Unreal Engine 5.8、Blender 5.1以降、Omniverse Kit 110.4（experimental）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- three.jsデモはリポジトリの`three-gvrm`ディレクトリで`npm install`を実行し、続けて`npm run dev`を実行する。README記載のデモでは`sample.gvrm`を`dance.fbx`で動かす。別のファイルを試す場合は`three-gvrm/public/data/`に置く。

## 変更履歴

- 2026-12-20: 初回登録

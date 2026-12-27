---
name: "three-geospatial"
genre: "3d-motion"
url: "https://github.com/takram-design-engineering/three-geospatial"
repo: "takram-design-engineering/three-geospatial"
license: "MIT"
stars: 1844
language: "TypeScript"
created: "2024-08-30"
updated: "2026-05-27"
forks: 216
open_issues: 36
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 13045
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2137121217769279582"]
fetched_at: "2026-12-27T13:11:17.044046+00:00"
---

# three-geospatial

## 出来ること

- Three.jsでの地理空間レンダリングを補助するモジュール群。READMEには、大気散乱、地理空間ボリュメトリック雲、GISデータ描画の基礎機能、ポストプロセス効果が挙げられています。パッケージの状態はatmosphereとcloudsがBeta、coreとeffectsがAlphaです。

## 目的・背景

- READMEによると、既存のThree.jsやReact Three Fiber、3d-tiles-renderer、astronomy-engineなどと組み合わせ、必要な部分を選んで使うモジュール方式です。プロジェクトはWeb GISエンジンのレンダリング試作として始まり、TakramのEukarya向け業務に由来します。

## 依存関係

- READMEはThree.jsおよびR3Fとの併用に触れています。リポジトリの開発・導入手順ではpnpmを使います。Storybookの例でGoogle MapsやCesium Ionを使う場合は、各APIキーまたはトークンを環境変数に設定します。

## 実行条件

- README記載の開発手順は、リポジトリをcloneしてpnpm installを実行する方法です。Git LFSで管理された素材が必要な場合はGit LFSを導入し、git lfs pullを実行します。Storybookはnx storybookで起動でき、既定ポートは4400です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、`git clone git@github.com:takram-design-engineering/three-geospatial.git`、`cd three-geospatial`、`pnpm install`を実行します。Storybookを起動する場合は`nx storybook`を実行します。

## 変更履歴

- 2026-12-27: 初回登録

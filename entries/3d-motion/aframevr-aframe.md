---
name: "A-Frame"
genre: "3d-motion"
url: "https://github.com/aframevr/aframe"
repo: "aframevr/aframe"
stars: 17752
forks: 4412
open_issues: 354
size_kb: 943599
language: "JavaScript"
created: "2015-09-15"
updated: "2026-07-13"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ame18036394/status/2134519850924159301"]
fetched_at: "2026-12-21T10:35:42.701744+00:00"
---

# A-Frame

## 出来ること

- HTMLの a-scene 内に箱、球、円柱などを配置し、位置・回転・色を指定できる。three.js上のエンティティ・コンポーネント構造を利用でき、アニメーション、照明、空間音声などの組み込み機能がある。WebXR対応ブラウザーを備えた機器でAR・VRを利用できるとREADMEは説明する。

## 目的・背景

- ブラウザー向けの3D・AR・VRシーンを宣言的HTMLで構築するためのWebフレームワーク。JavaScript、DOM、three.js、WebXR、WebGLにもアクセスできる。

## 依存関係

- three.js上に構築されている。npmでaframeを導入できる。雨や海面などのREADMEの拡張例では追加のコミュニティ製コンポーネントを読み込む。

## 実行条件

- 通常のシーンはデスクトップやスマートフォンでも利用可能とされる。ヘッドセットでのAR・VRにはWebXR対応ブラウザーが必要。ローカルでVR例を試す場合、READMEはHTTPS起動と同一ネットワークへの接続を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- HTMLファイルを作り、headに <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script> を追加する。bodyに <a-scene><a-box position="0 1 -3" color="#4CC3D9"></a-box></a-scene> を配置し、ブラウザーで開く。npmを使う場合は npm install --save aframe を実行する。

## 変更履歴

- 2026-12-22: 初回登録

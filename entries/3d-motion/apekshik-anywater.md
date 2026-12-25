---
name: "AnyWater"
genre: "3d-motion"
url: "https://github.com/apekshik/anywater"
flags: ["unverified"]
risk_notes: "MITは原作者のソースコードと文書に適用され、第三者のコード・モデル・録音・ロゴには別条件がある。ライブの泡制御はThree.js限定。BlenderとUnrealは既定設定のベイク済みシミュレーションを使用する。"
repo: "apekshik/anywater"
stars: 238
forks: 42
open_issues: 1
size_kb: 184233
language: "Python"
created: "2026-12-16"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 20
commits_90d: 20
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133517588168630273"]
fetched_at: "2026-12-25T04:56:30.469264+00:00"
---

# AnyWater

## 出来ること

- Blender 5.2、Unreal Engine 5.8、Three.js向けの海洋シーンを配布。BlenderではAnyWater.blendの146フレームをレンダリングし、Leadでシャチのアニメーション、Shader Editorで海面を編集できる。Orca.blendからシャチ単体を追加できる。

## 目的・背景

- 海面近傍の変位、白波の履歴、飛沫のタイミングを共有し、異なるレンダラーで同じ海中ショットを制作する。照明、微細な波紋、シェーディングはレンダラーごとに異なる。

## 依存関係

- 岸辺のThree.jsビルドにはNode.jsとuvを使用。ブラウザーのライブ海洋、Dive、CompareはChromeでローカル起動でき、ビルドやサーバーは不要。DiveにはWebGL 2と浮動小数点レンダーターゲットが必要。

## 実行条件

- 配布ZIPを展開して対応アプリで開く。Matched.htmlには追加のMatched-Three.zipが必要で、記録済み波・飛沫データを約1 GB読み込む。第三者素材の利用条件は個別の通知・クレジットを参照する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Blender用ZIPを展開し、AnyWater.blendを開いて146フレームをレンダリングする。シャチ単体はOrca.blendのObject → OrcaからAppendする。岸辺のライブ制御を試す場合はリポジトリ直下でnpm ci、npm run build:shorelineを順に実行し、out/shoreline/index.htmlをChromeで開く。Coast → Edgeを選び、3.7秒で一時停止してSettings → Foamを調整する。

## 変更履歴

- 2026-12-25: 初回登録

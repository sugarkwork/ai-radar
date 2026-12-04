---
name: "PlayCanvas Model Viewer"
genre: "other"
url: "https://github.com/playcanvas/model-viewer"
repo: "playcanvas/model-viewer"
license: "MIT"
stars: 714
language: "TypeScript"
created: "2020-07-13"
updated: "2026-11-06"
forks: 121
open_issues: 19
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 3
size_kb: 176446
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120486712447255004"]
fetched_at: "2026-12-02T21:16:22.580601+00:00"
---

# PlayCanvas Model Viewer

## 出来ること

- PlayCanvas glTF scene viewer。READMEによるとglTF 2.0シーンを読み込める。埋め込み型glTFとバイナリーglTF（GLB）は3Dビューへドラッグして読み込み、展開済みglTFは親フォルダーをドラッグして読み込む。画像をドラッグして背景に設定でき、単一のPNG・JPG・HDR画像は正距円筒図法、6枚の画像はキューブマップとして扱う。`load`/`assetUrl` URLパラメーターで読み込むシーンのURLを指定し、`cameraPosition`で初期カメラ位置を指定できる。

## 目的・背景

- PlayCanvasのglTFシーンを表示するビューアー。READMEは「blazingly fast」「100% compliant」と述べているが、速度と適合性の独立した検証結果はREADMEに示されていない。

## 依存関係

- READMEに記載のビルドツールはViteとesbuild。基盤ライブラリーとしてPlayCanvas Engine、Observer、PCUIを挙げている。

## 実行条件

- ビルドにはNode.js v22.22以上が必要。`npm install`の後に`npm run build`を実行すると`dist`へ出力される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公開ライブ版は https://playcanvas.com/model-viewer 。ローカルでビルドする場合はNode.js v22.22以上を用意して`npm install`、`npm run build`を実行する。ローカルモデルの読み込み時は、READMEはモデルのあるディレクトリーで`npx server --cors`を実行するよう案内している。

## 変更履歴

- 2026-12-04: 初回登録

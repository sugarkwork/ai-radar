---
name: "wobble FX"
genre: "3d-motion"
url: "https://github.com/dxu/wobble-fx"
repo: "dxu/wobble-fx"
license: "MIT"
stars: 60
language: "JavaScript"
created: "2026-12-23"
updated: "2026-12-25"
forks: 7
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 132410
archived: false
flags: ["unverified"]
risk_notes: "READMEには各ラボが利用するモデル・テクスチャ・数式のライセンスは各ラボのREADMEに記載するとありますが、その詳細は提示資料に含まれていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/BeyondTheBoxCN/status/2136250582755115142"]
fetched_at: "2026-12-25T22:36:18.890387+00:00"
---

# wobble FX

## 出来ること

- ゲームエフェクトを、操作できるシーンで分解して確認できます。READMEには「Realistic water」ラボが掲載され、平らな青い水面を森の池のような見た目にするデモとソースが案内されています。

## 目的・背景

- ゲームエフェクトの仕組みを個別のラボで調べられるようにするリポジトリです。READMEによると、各ラボは単独で動作し、フォルダ単位で取り出せます。

## 依存関係

- Git、Python 3、WebGL 2対応ブラウザーが必要です。デモはJavaScriptとGLSLシェーダーで、Three.jsを使用します。

## 実行条件

- READMEにはビルドやインストールは不要とあります。ローカルで実行するには、リポジトリをcloneし、対象ラボのdocsディレクトリをPythonのHTTPサーバーで配信します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`git clone --depth 1 https://github.com/dxu/wobble-fx.git`、`cd wobble-fx`、`python3 -m http.server 8000 --bind 127.0.0.1 --directory realistic-water/docs`です。その後、ブラウザーでローカルサーバーを開きます。

## 変更履歴

- 2026-12-25: 初回登録

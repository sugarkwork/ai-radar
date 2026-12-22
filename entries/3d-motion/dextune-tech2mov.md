---
name: "Tech2Mov"
genre: "3d-motion"
url: "https://github.com/dextune/tech2mov"
repo: "dextune/tech2mov"
stars: 1
forks: 0
open_issues: 0
size_kb: 214430
language: "Python"
created: "2026-12-20"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 12
commits_90d: 12
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/dextune/status/2135329602985980301"]
fetched_at: "2026-12-22T13:25:41.986252+00:00"
---

# Tech2Mov

## 出来ること

- Three.js WebGL2を使い、技術・工学の3D断面を8ビット風の縦型動画として制作する。READMEによると270×480で描画し、最近傍補間で4倍に拡大する。ブラウザーでは時刻指定で場面を確認できる。作例にはMP4とGIFへのリンクがある。

## 目的・背景

- モデル、タイムライン、HUD、音声をコードで管理し、技術解説Shortsを制作するためのフレームワーク。著者は研究・事実確認とヘッドレス検証の工程を説明している。

## 依存関係

- README記載の要件はNode.js 18以上、Python 3.10以上、FFmpeg / FFprobe。Python依存関係はrequirements.txt、共有Three.jsはnpmで導入する。音声処理にはNumPyとSciPyを使用すると記載されている。

## 実行条件

- READMEではワークスペース直下からHTTPサーバーを起動し、各プロジェクトのengine/index.htmlを開く。時刻指定には ?t=19.5、再生には ?preview=1 を使用する。OS別の対応条件は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ワークスペース直下で順に実行する。
```bash
pip install -r requirements.txt
playwright install chromium
npm install
npm test
npm run verify:all
python3 -m http.server 8080
```
ブラウザーで対象プロジェクトのengine/index.htmlにアクセスし、必要なら ?t=19.5 を付ける。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "World Turtle (three.js)"
genre: "3d-motion"
url: "https://github.com/crossps/world-turtle-3js"
repo: "crossps/world-turtle-3js"
license: "unknown"
stars: 45
language: "JavaScript"
created: "2026-12-10"
updated: "2026-12-10"
forks: 9
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 480
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2132022715402109229"]
fetched_at: "2026-12-27T02:42:20.709611+00:00"
---

# World Turtle (three.js)

## 出来ること

- READMEによると、巨大なカメの背に広がる地形を飛行する、50秒・1080p60のループ映像をthree.js（WebGL2）でリアルタイム描画します。フレーム番号から描画が決まる構成で、任意の時刻を表示してシェーダーや値を確認できます。静止画の選択レンダリングと、全3,000フレームの動画レンダリング手順も掲載されています。

## 目的・背景

- READMEは、このリポジトリを映像のソースコードとして説明し、映像モデルや画像モデル、映像素材、テクスチャパックで生成したものではないとしています。映像は無音と記載されています。これらはREADMEの説明であり、独立した検証結果ではありません。

## 依存関係

- READMEの手順ではPython依存関係を`requirements.txt`からインストールします。動画レンダリングはPlaywright経由でheadless ChromeまたはEdgeを操作し、ffmpegをPATH上で利用します。既定のブラウザーが使えない場合はPlaywrightのChromiumをインストールする選択肢も記載されています。

## 実行条件

- READMEは、リアルタイム再生にWebGL2対応の最近のGPUが必要としています。再生はChromeまたはEdgeを案内しています。レンダリング時は`FILM_BROWSER`でブラウザー、`FILM_ANGLE`でANGLEバックエンドを指定できます。必要なGPU性能や各環境での実行可否はREADMEからは確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドを順に実行します：`pip install -r requirements.txt`、`python -I tools/gen_noise.py`、`python -I tools/terrain.py`、`python -I tools/timeline.py`、`python -I tools/scatter.py`、`python -I tools/turtle_mesh.py`、`python -I tools/serve.py 8000`。その後、README指定のローカルページをChromeまたはEdgeで開きます。動画化する場合は`tools/render.py`を実行し、ffmpegがPATH上にあることを確認します。

## 変更履歴

- 2026-12-27: 初回登録

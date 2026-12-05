---
name: "KAGAMI · 鏡"
genre: "other"
url: "https://github.com/Florencvv/kagami"
repo: "Florencvv/kagami"
license: "MIT"
language: "JavaScript"
created: "2026-11-05"
updated: "2026-11-05"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 24069
archived: false
flags: ["unverified"]
risk_notes: "性能値（1フレーム約460 ms、全編レンダリング約15.5分）はREADMEの作者報告で、独立した実測ではない。"
stars: 0
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/flxrnc/status/2119767056773955946"]
fetched_at: "2026-11-24T22:14:31.218619+00:00"
---

# KAGAMI · 鏡

> 出典の確認日時: 2026-11-24 22:13 UTC ～ 2026-11-24 22:14 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- three.js（r160、WebGL2）でシーンを描き、独自の複数パス描画でセル画風の線や絵具風背景、鏡面反射、光や粒子などを表現するアニメ短編を制作・再生できる。READMEは84秒、2016フレーム、24 fps、40ショットの作品と説明する。再生用のdist/kagami.htmlは単一ファイルで、オフライン動作すると記載されている。

## 目的・背景

- READMEによると、映像・音響・テクスチャをコードで生成し、画像・動画生成モデルやダウンロード素材を使わずにアニメ短編を制作した。映像の各フレームは時刻から決まるため、任意順でレンダリングでき、分割・再開に対応すると作者は説明している。

## 依存関係

- READMEに記載された要件はPython 3.11以降、requirements.txtのPythonパッケージ、PlaywrightのChromium、ffmpeg。WindowsではbashスクリプトにGit Bashを利用できる。

## 実行条件

- 再生用HTMLはダウンロードしてブラウザで開くとオフラインで動作するとREADMEに記載。ライブ再生・スクラブやスチル取得には静的サーバーを起動する。フルビルドではGPUを使った映像レンダリング、音響合成、ffmpegによるエンコードを行う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 作品を見るにはdist/kagami.htmlをダウンロードしてブラウザで開く。ソースから試す場合は依存環境を用意し、`python tools/serve.py 8750`でサーバーを起動してブラウザからアクセスする。フルビルド手順はREADMEの`tools/chunks.sh`、`tools/sound/build.py`、`tools/finalize.sh`、`tools/player.py`を順に実行する。

## 変更履歴

- 2026-12-05: 初回登録

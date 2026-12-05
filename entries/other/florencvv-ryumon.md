---
name: "RYŪMON · 竜門"
genre: "other"
url: "https://github.com/Florencvv/ryumon"
repo: "Florencvv/ryumon"
license: "MIT"
stars: 2
language: "JavaScript"
created: "2026-11-05"
updated: "2026-11-05"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 24316
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された描画速度・所要時間・成果物のサイズなどは投稿者の説明であり、独立実測ではない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/flxrnc/status/2118314927681089619"]
fetched_at: "2026-11-24T14:09:29.433410+00:00"
---

# RYŪMON · 竜門

> 出典の確認日時: 2026-11-24 14:08 UTC ～ 2026-11-24 14:09 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- three.js（r160、WebGL2）と独自のマルチパス描画処理で、セル画風のキャラクターと絵画風背景を組み合わせたアニメを制作・再生する。READMEでは、時刻から独立してフレームを描画でき、分割レンダリングを再開できると説明している。完成映像を含む単体HTMLプレイヤーをブラウザーでオフライン再生する手順もある。

## 目的・背景

- 鯉のHiが滝を登り、竜へ変化する88秒の短編。READMEによると、映像はコードで描画し、画像・動画モデルや外部アセットを使わず、音響もPythonで合成して制作した。制作では共有の制作資料と担当別の並行作業を用いたと説明している。

## 依存関係

- README記載の要件はPython 3.11以上、`requirements.txt` のPythonパッケージ、PlaywrightのChromium、ffmpeg。描画にはthree.js r160とWebGL2を使う。シェルスクリプトの実行にはbashが必要で、WindowsではGit Bashを利用できると記載されている。

## 実行条件

- ライブ再生・確認には静的サーバーを使う。README付属のサーバーは `python tools/serve.py 8760` で起動する。完成映像の生成は、分割描画、音響合成、映像の最終化、単体プレイヤー作成の各手順を実行する。README記載の目安では、全編の描画は中程度のデスクトップGPUで約22分、エンコードは約3分。これらの所要時間は投稿者の報告。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 要件を導入し、`python tools/serve.py 8760` を実行してブラウザーで作業画面を開く。完成版を作る場合は、READMEの順に `bash tools/chunks.sh 2 8760`、`python tools/sound/build.py`、`bash tools/finalize.sh`、`python tools/player.py` を実行する。最終段階で `dist/ryumon.html` が生成されるとREADMEに記載されている。

## 変更履歴

- 2026-12-05: 初回登録

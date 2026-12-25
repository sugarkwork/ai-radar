---
name: "DH_live (mini)"
genre: "video-gen"
url: "https://github.com/kleinlee/DH_live"
license: "unknown"
flags: ["unverified"]
risk_notes: "39 MflopsはREADME記載のmini版の値で、mini2.0は52 Mflops。圧縮サイズも本文の3MBと更新履歴のgzip 2MB未満で対象条件が明確でない。商用Web利用では形象のロゴ除去に別途授权が関係すると作者が記載している。モデルファイルの利用条件は添付READMEだけでは不明。 GitHub APIでライセンスを確認できていません。"
repo: "kleinlee/DH_live"
stars: 2281
forks: 459
open_issues: 13
size_kb: 36397
language: "Python"
created: "2024-07-30"
updated: "2026-08-16"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/crazyMLguy/status/2136293172389224939"]
fetched_at: "2026-12-25T05:41:57.717699+00:00"
---

# DH_live (mini)

## 出来ること

- 動画を元に2Dデジタルヒューマンを生成し、音声に合わせた動画合成やブラウザーでの推論を行う。作者によれば個人ごとの追加学習は不要。VAD、ASR、LLM、TTS、デジタルヒューマンを接続するリアルタイム対話サービスも提供する。

## 目的・背景

- モバイルブラウザーでも動かせる軽量なデジタルヒューマン推論を目指すプロジェクト。READMEではminiを1フレーム39 Mflops、mini2.0を52 Mflopsとし、後者では顔解像度を184に向上させたと説明している。

## 依存関係

- Conda、Python 3.11、PyTorch、requirements.txtの依存パッケージと別途配布されるモデルファイルを使用する。READMEには動画生成、音声特徴、人顔検出、顔ランドマーク、背景除去の各モデルが列挙されている。GPUがない場合はCPU版PyTorchを利用できると記載されている。

## 実行条件

- READMEの対応表ではWindowsで動画前処理、オフライン動画合成、Webサーバー構築、リアルタイム対話に対応。Linux/macOSではオフライン動画合成に非対応。音声ファイルによるオフライン合成にはモノラル16 kHz WAVを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリの環境を作成し、PyTorchとrequirements.txtをインストールする。READMEの配布先からモデルを取得してcheckpoint/に展開する。簡易利用は `python app.py`。Webデモは `python data_preparation_mini.py video_data/000002/video.mp4 video_data/000002 --matting`、`python data_preparation_web.py video_data/000002` の順に実行し、生成したassetsの対応ファイルをWeb用assetsに配置して `python web_demo/server.py` を起動する。ブラウザーで `http://localhost:8888/static/MiniLive.html` を開く。

## 変更履歴

- 2026-12-25: 初回登録

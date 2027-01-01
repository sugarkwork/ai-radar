---
name: "ShotReview Kit"
genre: "other"
url: "https://github.com/itsdways/shot-review-kit"
repo: "itsdways/shot-review-kit"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-30"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 253
archived: false
flags: ["unverified"]
risk_notes: "READMEではmacOS上のPython 3.14とFFmpeg 8.0でローカルテスト済みとされ、他OSは未検証。サンプル時刻は可変フレームレート等でフレーム精度を保証せず、映像の申告された出所も証明しない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138432449374035990"]
fetched_at: "2027-01-01T21:53:52.069768+00:00"
---

# ShotReview Kit

## 出来ること

- ローカルのJSONショット計画を検査し、FFprobeで各動画の寸法、平均FPS、長さ、音声の有無を調べる。各ショットから3フレームを抽出し、カメラ・音響メモ付きの静的HTMLコンタクトシート、編集可能なカットリストCSV、ソースSHA-256を含むレシートを生成する。レシートを比較して、ソース差し替え、トリム、ラベル、メモ、順序の変更を表示する。編集済み動画のレンダリング、音声合成、映像の申告上の出所証明は行わない。

## 目的・背景

- ゲーム開発者、アニメーター、制作エージェント向けに、予告編の説明だけでなく実際のショットをローカルで確認し、レビュー間で素材の変更を把握するためのツール。

## 依存関係

- Python 3.10以上、PATH上のFFmpeg/FFprobe（PNG出力対応）。デモ生成にはlibx264エンコーダーも必要。Pythonパッケージの追加インストールは不要。

## 実行条件

- READMEではmacOS上のPython 3.14、FFmpeg 8.0でローカルテスト済み。他のOSは検証されていない。入力はローカルのMP4、MOV、M4V、WebM、MKV。最大150ショット、ソース1本あたり10 GiB、マニフェスト512 KiB。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/itsdways/shot-review-kit.git` の後、`cd shot-review-kit`。`python3 examples/make_demo.py` で合成デモ動画を生成し、`python3 shot_review.py validate examples/shotlist.json` でJSONとローカルパスを検査する。`python3 shot_review.py review examples/shotlist.json --out review` でレビューを作成し、ファイルマネージャーから `review/index.html` を開く。変更比較は別の出力先を使い、`python3 shot_review.py compare review/receipt.json review-next/receipt.json` を実行する。

## 変更履歴

- 2027-01-01: 初回登録

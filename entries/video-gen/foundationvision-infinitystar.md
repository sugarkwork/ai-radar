---
name: "InfinityStar"
genre: "video-gen"
url: "https://github.com/FoundationVision/InfinityStar"
repo: "FoundationVision/InfinityStar"
license: "MIT"
stars: 800
language: "Python"
created: "2025-09-08"
updated: "2026-04-16"
forks: 33
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 105938
archived: false
flags: ["unverified"]
risk_notes: "性能や速度に関する数値はREADME内の作者側の主張で、独立した実測ではありません。MIT表記はプロジェクトのライセンスであり、公開チェックポイント自体の利用条件はこのREADMEだけでは確認できません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136540732563308940"]
fetched_at: "2026-12-25T23:27:59.583248+00:00"
---

# InfinityStar

## 出来ること

- 公式READMEでは、テキストからの画像・動画生成、画像からの動画生成、動画の継続生成、複数プロンプトを使う対話型の長尺動画生成に対応すると説明されています。720p動画生成、480pの可変長動画生成、480pの対話型動画生成用スクリプトが案内されています。

## 目的・背景

- READMEは、空間と時間の依存関係をまとめて扱う離散自己回帰型の視覚生成フレームワークとして紹介しています。性能・速度の評価値はREADME記載の作者側の報告です。

## 依存関係

- READMEでは学習高速化にFlexAttentionを使い、torch>=2.5.1が必要とされています。その他のpipパッケージはrequirements.txtからインストールする手順です。

## 実行条件

- READMEに示された推論手順はPython 3系で各スクリプトを実行する形式です。必要な計算資源、対応OS、モデルチェックポイントの個別利用条件はREADME内で確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. torch>=2.5.1を用意する。2. `pip3 install -r requirements.txt`を実行する。3. 720p動画は`python3 tools/infer_video_720p.py`、480p動画は`python3 tools/infer_video_480p.py`、対話型480p動画は`python3 tools/infer_interact_480p.py`を実行する。480p可変長生成はスクリプト内の`generation_duration`を5または10に設定します。

## 変更履歴

- 2026-12-25: 初回登録

---
name: "LTA"
genre: "video-gen"
url: "https://github.com/joon-stack/LTA"
flags: ["unverified"]
risk_notes: "READMEは長期カメラ制御などの効果を主張していますが、独立した実機検証は確認していません。学習には複数データセットと複数GPUを使う手順が記載されており、記載環境での再現性は未確認です。"
repo: "joon-stack/LTA"
stars: 12
forks: 0
open_issues: 0
size_kb: 298436
language: "Python"
created: "2026-12-03"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2132962152042709436"]
fetched_at: "2026-12-26T08:02:09.167667+00:00"
---

# LTA

## 出来ること

- 動画からカメラ姿勢の教師なしで潜在アクションを学習し、そのアクションでWan2.1-T2V-1.3Bベースの動画ワールドモデルを制御するための学習コードです。READMEには、事前学習済みモデルを使い、入力動画の最初の13フレームを観測して次の64フレームを生成する手順と、別動画の動きを制御に使う例があります。長期制御などの効果はREADMEの著者による説明で、独立検証は未確認です。

## 目的・背景

- READMEによると、LTAは動画から潜在アクションを学習し、注意機構内の変換として扱います。プロジェクトはNVS（novel view synthesis）モデルと、その潜在アクションを使う動画ワールドモデルで構成されています。

## 依存関係

- READMEの導入手順ではPython 3.12のconda環境と`requirements.txt`を使います。Wanの各段階には別の仮想環境と`wan_lta/requirements.txt`、Wan2.1-T2V-1.3Bの重みが必要です。Wanのプレビュー動画作成には`ffmpeg`と`ffprobe`が必要で、`ffmpeg`は`drawtext`フィルターを含むビルドが必要とされています。

## 実行条件

- 生成時は、少なくとも77フレームある動画ファイルまたはフレームフォルダーを入力します。READMEの学習例では4 GPUを指定しています。データセットを使った学習ではRealEstate10K、CO3Dv2、DL3DV、MVImgNetと各データの公式レイアウトを前提にしています。README記載のコマンドが他の環境で動作するかは未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの生成例では、まず`hf download quiet-storm/LTA --local-dir checkpoints`で事前学習済みモデルを取得し、Wan2.1-T2V-1.3Bの重みもREADME記載のコマンドで用意します。その後、`_deps/wan-env/bin/python generate.py --run checkpoints/lta_wan_dmd200 --video my_clip.mp4 --action-video other_clip.mp4 --out out/generated.mp4`を実行します。`--action-video`は別動画の動きを入力する例です。

## 変更履歴

- 2026-12-26: 初回登録

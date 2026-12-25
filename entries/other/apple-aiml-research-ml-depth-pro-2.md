---
name: "Depth Pro 2"
genre: "other"
url: "https://github.com/apple-aiml-research/ml-depth-pro-2"
repo: "apple-aiml-research/ml-depth-pro-2"
license: "unknown"
stars: 1102
language: "Python"
created: "2026-11-03"
updated: "2026-11-20"
forks: 67
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 684139
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのREADMEでは、コードとモデル重みのライセンスおよび利用条件を確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123748201580610010"]
fetched_at: "2026-12-25T21:17:54.388606+00:00"
---

# Depth Pro 2

## 出来ること

- 公式READMEによると、通常のカメラで撮影した写真、動画、ライブカメラ映像から、各画素の深度をメートル単位で推定します。動画ではフレームを共同処理し、深度を入力解像度で出力します。PNG、MP4、16-bit PNG、NPZ形式で結果を保存できます。

## 目的・背景

- READMEは、物体の境界で鮮明な深度を得て、動画のフレーム間で深度を安定させるモデルとして説明しています。大きいモデルほど深度が鮮明で安定し、小さいモデルほど高速とされています。これは公式READMEの説明です。

## 依存関係

- READMEの基本手順ではuvを使います。Python例ではdepth_pro_2、PyAV（av）などを使用します。READMEにはトレーニング用コードと評価用コードは含まれないとあります。

## 実行条件

- README記載のコマンド実行環境はLinuxまたはApple silicon Macです。NVIDIA GPU（CUDA）、Apple silicon GPU（MPS）、CPUのうち最初に利用可能なデバイスで実行します。初回は既定のH+モデル重み（3.5 GB）をダウンロードします。MacデモはApple silicon、macOS 15以降、Xcode 16が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvをインストールしてリポジトリを取得した後、写真は `uv run depth-pro-2 predict -i assets/example.jpg -o out/`、動画は `uv run depth-pro-2 predict -i assets/example.mp4 -o out/` で処理します。ノートPCで小さいモデルを使う場合は `-m depthpro2-s` を追加します。

## 変更履歴

- 2026-12-25: 初回登録

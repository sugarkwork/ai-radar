---
name: "WeMM-Video"
genre: "video-gen"
url: "https://github.com/Tencent/WeMM-Video"
repo: "Tencent/WeMM-Video"
license: "unknown"
stars: 347
language: "Python"
created: "2026-11-17"
updated: "2026-12-03"
forks: 20
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 18
size_kb: 49737
archived: false
flags: ["unverified"]
risk_notes: "READMEの能力・ベンチマーク記述はリポジトリ作者による説明で、独立検証ではありません。モデル重みごとの利用条件はREADMEに示されたリンク先を含め今回の確認範囲では不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2123930230419009730"]
fetched_at: "2026-12-26T06:43:54.538398+00:00"
---

# WeMM-Video

## 出来ること

- テキスト・画像・音声・動画を入力し、テキストで応答する中国語・英語対応のマルチモーダルモデル群。動画ではフレームと元音声を併用でき、音声や動画の理解・推論を扱うとREADMEは説明しています。動画生成機能の記載はありません。

## 目的・背景

- READMEによると、WeMM-Videoは音声と映像を共同で理解・推論するオープンソースの基盤モデル群で、2B、4B、9Bのdenseモデルと35B-A3BのMoEモデルを掲載しています。性能評価の記述は作者側の主張です。

## 依存関係

- READMEのQuick StartはPython 3.12、NVIDIA GPU、CUDA 12.9対応ドライバー、FFmpegを挙げ、Torch 2.10.0、torchvision 0.25.0、torchcodec 0.10.0、Transformers 5.2.0などをインストールします。

## 実行条件

- READMEの例はHugging Faceから2B BF16チェックポイントとprocessorを読み込みます。モデルコードを有効にするtrust_remote_codeの利用前にコードを確認し、重みとコードを固定するにはrevisionにコミットSHAを指定するよう注意しています。低リソース確認例ではfps、max-frames、total-pixelsを小さくできます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.12環境とNVIDIA GPU等を用意し、README記載のPyTorch CUDA 12.9向け依存関係とTransformers等をインストールします。プロジェクトルートからREADMEのPython例を実行し、AutoProcessorとAutoModelForImageTextToTextでモデルを読み込み、processor.apply_chat_templateでテキスト・画像・音声・動画入力を渡します。動画と元音声を併用する例では入力typeにvideo_audioを指定します。

## 変更履歴

- 2026-12-26: 初回登録

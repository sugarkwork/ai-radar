---
name: "Apple FLiTo"
genre: "3d-motion"
url: "https://huggingface.co/apple/FLiTo"
model: "apple/FLiTo"
license: "apple-amlr"
flags: ["unverified"]
risk_notes: "投稿者が報告したM3 Maxで10.17秒・882,112 splatsという結果は独立確認していない。公式READMEの速度値は別の実行環境・測定条件での記載。モデル重みのライセンス条件は、確認したREADMEのコードライセンス説明だけでは特定できない。"
downloads: 0
likes: 138
created: "2026-12-14"
updated: "2026-12-17"
type: "model"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/calebfahlgren/status/2133614002139988278"]
fetched_at: "2026-12-17T23:19:57Z"
---

# Apple FLiTo

## 出来ること

- 投稿者はM3 Maxでアヒル画像から882,112 splatsを10.17秒で生成・保存したと報告している。この値は投稿者による報告であり、独立測定ではない。

## 目的・背景

- LiToの潜在トークン生成を蒸留した高速な画像から3D生成モデルとして公開されている。公式READMEでは、学習データにObjaverseとObjaverseXLを使用し、人間や動物のデータが少ないため、それらの生成結果は一般的な物体より劣ると説明している。

## 収録ファイル

- モデルページには1ステップ版・4ステップ版などのチェックポイントがある。公式READMEは、デモと学習レシピがチェックポイントをダウンロードして使うと説明している。

## 実行条件

- 公式READMEによると、デモはApple silicon搭載のmacOS 14以降、またはGPU付きLinuxで動作する構成。環境管理にpixi 0.82.0を使い、READMEのpixi.lockはPython 3.11、PyTorch 2.9.1、CUDA 12.8などを固定している。LinuxではNVIDIAドライバーCUDA 12.8（R570以降）が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順は、リポジトリをサブモジュール込みでcloneし、macOSでは `bash env/setup_mac.sh`、Linuxのデモ専用環境では `PIXI_ENV=infer bash env/setup.sh` を実行してから、`pixi run python demos/flito/fastapi_flito_demo.py --port 8000`（Linuxデモ専用環境では `pixi run -e infer ...`）でサーバーを起動する。ブラウザーで `http://localhost:8000` を開き、画像をアップロードする。

## 変更履歴

- 2026-12-17: 初回登録

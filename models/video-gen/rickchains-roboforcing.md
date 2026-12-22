---
name: "RoboForcing"
genre: "video-gen"
url: "https://huggingface.co/rickchains/RoboForcing"
flags: ["unverified"]
risk_notes: "READMEはベースモデルの追加構成要素を指定するが、具体的な取得先は明記していない。推論例には行動キーポイントの指定がなく、その入力方法はREADMEだけでは不明。"
model: "rickchains/RoboForcing"
downloads: 0
likes: 0
created: "2026-12-17"
updated: "2026-12-19"
license: "apache-2.0"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134151742585540925"]
fetched_at: "2026-12-22T14:02:00Z"
---

# RoboForcing

## 出来ること

- 初期画像と動作条件に基づき、ロボットや人の手の操作に伴う将来の映像を生成する動画世界モデル。公式実装は2次元キーポイントとカメラ姿勢を条件として利用する。

## 目的・背景

- 異なるロボット形状と人の手の動作を共通の画像座標で表現する研究。著者らは7,227時間の動画で学習し、4ステップ生成器を評価したと報告している。99件の評価で40ステップ教師に対し全画面PSNRの中央値が0.45 dB改善したという。独立実測は未実施。

## 収録ファイル

- 公式READMEによると、4ステップ因果生成用のBF16 Transformer重みは約56.23 GB。推論コードは https://github.com/UNIA0735/roboforcing-code で公開されている。

## 実行条件

- READMEはPython 3.12、PyTorch 2.13、CUDA 12.6を指定。VAE、text_encoder、processor、scheduler、model_index.jsonを含むベースモデル構成が別途必要。コードのライセンスはApache 2.0。OSの明示的な対応範囲はREADMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEではリポジトリ環境で uv sync を実行し、huggingface-cli download rickchains/RoboForcing --local-dir ./checkpoints/roboforcing で重みを取得する手順を示す。重みをモデルディレクトリの transformer/ に配置する。4 GPUの例は torchrun --nproc_per_node=4 -m lingbot_video.runner --model-dir ./assembled_model --image ./sample_frame.png --prompt "A dual-arm robot manipulates objects on the table." --num-frames 81 --num-inference-steps 4 --guidance-scale 1.0 --output ./out.mp4 。実用性・再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録

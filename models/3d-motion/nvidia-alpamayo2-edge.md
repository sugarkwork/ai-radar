---
name: "NVIDIA Alpamayo 2 Edge"
genre: "3d-motion"
url: "https://huggingface.co/nvidia/Alpamayo2-Edge"
model: "nvidia/Alpamayo2-Edge"
license: "openmdw-1.1"
downloads: 56772
likes: 160
created: "2026-08-12"
updated: "2026-11-10"
flags: ["unverified"]
risk_notes: "モデルカード概要は「2B parameters」とする一方、同カード記載の内訳はbackbone 2.45Bとaction expert 0.2Bで一致しないため、総パラメータ数は要確認。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/NVIDIAAI/status/2138365314505335201"]
fetched_at: "2026-12-31T16:03:08Z"
---

# NVIDIA Alpamayo 2 Edge

## 出来ること

- 画像、ナビゲーション指示、車両の移動履歴を入力し、運転に関する因果説明テキストと将来軌跡を生成するvision-language-actionモデル。公式READMEの推論例は6カメラ画像とego historyを使い、64個の将来姿勢を0.1秒間隔で出力する。モデルカードはシーンについての自由形式質問応答も記載。

## 目的・背景

- 自動運転システムの計画・意思決定向けに、車載推論や追加学習の出発点としてNVIDIAが公開。モデルカードはNVIDIA DRIVE AGX Thorへの展開を用途として挙げる。

## 収録ファイル

- Hugging Face配布ページにはモデル重みと設定等を含むチェックポイントがある。公式READMEによると重みシャード、tokenizer、processor、configurationが含まれ、モデル本体は約5.3 GB。推論サンプルと画像データはGitHubリポジトリおよび別途アクセスするPhysicalAI-AVデータセット側にある。

## 実行条件

- 公式README記載の標準推論環境はLinux、NVIDIA GPU、BF16対応、互換CUDAドライバー、Python 3.12、uv。BF16例ではGPUメモリ16 GB以上を推奨し、入力や候補数によって追加メモリが必要。PyTorch 2.8.0、torchvision 0.23.0、Transformers 5.17.0を使用。標準attentionはPyTorch SDPA。高速化経路にはFlashAttention 2が必要。例のデータ取得にはHugging FaceでPhysicalAI-Autonomous-Vehiclesへのアクセス承認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- NVlabs/alpamayo2-edge公式READMEのSetupに従って環境を作成し、`python -m alpamayo2_edge.inference --help`でCLIを確認する。READMEの例では`--model-id nvidia/Alpamayo2-Edge`、`--manifest examples/nav_samples.json`、`--output outputs/physicalai-nav`を指定して推論する。データセット例ではHugging Face認証とデータセット利用条件への同意が必要。実行例は公式文書に記載された手順であり、この候補の独立した実機検証を示すものではない。

## 変更履歴

- 2026-12-31: 初回登録

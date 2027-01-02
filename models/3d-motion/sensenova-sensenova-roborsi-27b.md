---
name: "SenseNova-RoboRSI-27B"
genre: "3d-motion"
url: "https://huggingface.co/sensenova/SenseNova-RoboRSI-27B"
model: "sensenova/SenseNova-RoboRSI-27B"
license: "apache-2.0"
downloads: 2723
likes: 30
created: "2026-11-17"
updated: "2026-11-27"
flags: []
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2126434550834253870"]
fetched_at: "2027-01-02T00:21:26Z"
---

# SenseNova-RoboRSI-27B

## 出来ること

- ロボット操作向けの視覚言語モデル。VLAポリシーに動作を要求し、その軌道を確認するか、コードでグリッパーの目標姿勢を計算して実行する。各行動後のカメラ観測とロボット状態を使い、次の行動を判断する。モデルカードではRoboDojo平均スコア34.7（Previewは10.0）と報告。実機試行はPiperの物体ピック・アンド・プレースが10回中6回、Piper Xのブロック積みが10回中9回。これらは配布者による限定条件の報告で、一般的な信頼性を示すものではない。

## 目的・背景

- VLAが提案する動作と、コードによるグリッパー目標の計算・補正をタスクに応じて使い分けるモデル。作者の説明では、実行結果や失敗の記録を使ってHarnessを改良し、改良後のツールで集めた軌跡を選別してモデル学習に用いる。実機への転移試験では、身体操作の事後学習に実ロボットデータを使わず、シミュレーションで学習した同じチェックポイントを使用したと報告されている。

## 収録ファイル

- Hugging Face配布物にはモデル重み、tokenizer、visual processor、chat templateが含まれる。モデルカードではSafetensors、27B parameters、BF16と記載。

## 実行条件

- 公式クイックスタート例はx86-64 Linux、BF16対応NVIDIA GPU 4基、互換NVIDIAドライバー、CUDA 12.9版vLLM 0.21.0を使用し、tensor parallelismでモデルを提供する構成。RoboRSI Harnessを使う場合のリポジトリREADMEはLinux/WSL、Python 3.10–3.12、Dockerを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの例では、vLLM 0.21.0のCUDA 12.9ビルドとhuggingface_hubを導入し、`hf download sensenova/SenseNova-RoboRSI-27B --local-dir "$MODEL_DIR" --exclude 'assets/*'`でチェックポイントを取得する。続いて`vllm serve`を4 GPU・BF16・tensor parallel size 4で起動し、`/health`およびOpenAI互換の`/v1/chat/completions`を確認する。GGUFを使う場合はモデルカード記載のllama.cpp用ガイドを参照。

## 変更履歴

- 2027-01-02: 初回登録

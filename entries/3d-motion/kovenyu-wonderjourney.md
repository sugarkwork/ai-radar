---
name: "WonderJourney"
genre: "3d-motion"
url: "https://github.com/KovenYu/WonderJourney"
repo: "KovenYu/WonderJourney"
license: "MIT"
stars: 774
language: "Python"
created: "2023-12-05"
updated: "2024-09-20"
forks: 47
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 368562
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行にはCUDA対応GPUと24GBのGPUメモリが必要。OpenAI APIキーも必要と記載されている。実用性・再現性は独立確認していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134159292894937387"]
fetched_at: "2026-12-22T11:44:08.243290+00:00"
---

# WonderJourney

## 出来ること

- 公式READMEは、画像を入力としてカメラ経路に沿う連続した3Dシーンを生成するプロジェクトとして紹介している。投稿文はテキスト記述も開始点にできると述べているが、このREADMEの手順では画像例を使う。READMEの例では、カメラの移動に合わせてフレームを生成し、出力を `output/56_village/{time-string}_merged` に保存する。

## 目的・背景

- 論文「WonderJourney: Going from Anywhere to Everywhere」に対応する研究プロジェクト。READMEの説明によると、Pytorch3Dをレンダリングに使用し、GPT-4でシーン記述を生成する。

## 依存関係

- README記載の導入手順は、Python 3.10、CUDA対応GPU、24GB GPUメモリ、PyTorch 1.13.0、torchvision、pytorch-cuda 11.6、Pytorch3D、fvcore、iopath、nvidiacub、`requirements.txt` の依存パッケージ、spaCyの `en_core_web_sm`、MiDaS DPTモデル、OpenAI APIキーを挙げている。

## 実行条件

- CUDA対応GPUが必要で、READMEは実行に24GBのGPUメモリを要求している。GPT-4によるシーン記述生成を使うためOpenAI APIキーを環境変数 `OPENAI_API_KEY` に設定する手順がある。

対応言語: READMEの追加例に中国語の詩句を `control_text` として使う例がある。これは例示であり、対応言語の網羅的な仕様は記載されていない。（出典: https://github.com/KovenYu/WonderJourney）
日本語対応: 日本語の対応可否はREADMEで明記されていない。（出典: https://github.com/KovenYu/WonderJourney）

## 最短手順

- READMEの例に沿う場合: リポジトリをcloneし、Python 3.10のmamba環境を作成。README記載のPyTorch/CUDAとPytorch3Dを導入し、`pip install -r requirements.txt` を実行する。spaCy英語モデルを導入し、OpenAI APIキーを設定してMiDaS DPTモデルをリポジトリ直下へ配置する。続いて `python run.py --example_config config/village.yaml` を実行する。詳細なコマンドは公式READMEを参照。

## 変更履歴

- 2026-12-22: 初回登録

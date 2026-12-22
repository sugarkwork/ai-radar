---
name: "HunyuanWorld-Voyager"
genre: "video-gen"
url: "https://github.com/Tencent-Hunyuan/HunyuanWorld-Voyager"
repo: "Tencent-Hunyuan/HunyuanWorld-Voyager"
license: "unknown"
flags: ["unverified"]
risk_notes: "公式README記載の性能・品質値やデモは独立検証していない。掲載手順の実用性・再現性も未確認。GPU要件は540p・バッチサイズ1で最低60GB、80GB推奨と記載。 GitHub APIでライセンスを確認できていません。"
stars: 1629
forks: 169
open_issues: 30
size_kb: 850094
language: "Python"
created: "2025-08-27"
updated: "2026-11-25"
archived: false
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Yarad_ai/status/2134303837624189034"]
fetched_at: "2026-12-21T19:31:46.754593+00:00"
---

# HunyuanWorld-Voyager

## 出来ること

- 公式READMEは、1枚の画像とユーザー指定のカメラ経路を条件に、世界整合性のある3D点群シーケンスを生成し、カスタム軌道でシーン動画を探索できると説明している。RGB・深度動画を整列して生成し、3D再構成に利用する機能も説明されている。性能表の数値はREADME掲載のWorldScoreベンチマーク結果であり、独立測定値ではない。

## 目的・背景

- 公式READMEによると、Voyagerは世界整合性を保つ動画拡散と長距離の世界探索を組み合わせる。学習用データ構築では任意の動画からカメラ姿勢とメートル単位の深度を推定する動画再構成パイプラインを提案し、実世界撮影とUnreal Engine合成を合わせた10万超の動画クリップを用いたと説明している。これらはプロジェクト側の説明。

## 依存関係

- 公式READMEはLinux向け手動導入でPython 3.11.9、PyTorch 2.4.0、torchvision 0.19.0、torchaudio 2.4.0、CUDA 12.4または11.8、requirements.txt、Transformers 4.39.3、flash-attnを案内している。READMEにはxDiT導入手順も続く。

## 実行条件

- 公式README記載の動画生成要件はバッチサイズ1・540pでGPUピークメモリ60GB。NVIDIA CUDA対応GPUが必要で、単一80GB GPUでテストしたとし、80GBを推奨している。テスト対象OSはLinux。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのLinux手順に従い、リポジトリをcloneしてディレクトリへ移動し、Python 3.11.9のconda環境を作成・有効化する。CUDA 12.4の場合は指定版のPyTorch一式とpytorch-cudaをcondaで導入し、`python -m pip install -r requirements.txt`、`python -m pip install transformers==4.39.3`、`python -m pip install flash-attn`を実行する。READMEはCUDA 12.4または11.8を推奨し、flash-attnにはCUDA 11.8以上が必要としている。

## 変更履歴

- 2026-12-22: 初回登録

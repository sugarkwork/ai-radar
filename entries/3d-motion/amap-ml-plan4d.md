---
name: "Plan4D"
genre: "3d-motion"
url: "https://github.com/AMAP-ML/plan4d"
repo: "AMAP-ML/plan4d"
stars: 39
forks: 2
open_issues: 0
size_kb: 1003
language: "Python"
created: "2026-11-19"
updated: "2026-11-24"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Machinedelusion/status/2125352006906937438"]
fetched_at: "2026-12-28T07:18:35.528784+00:00"
---

# Plan4D

## 出来ること

- READMEの説明では、観測したシーンとテキストで指定した動作から、将来の動画と動的3D表現を生成する。動画生成器と形状デコーダーが同じ潜在軌道を共有し、RGB、深度、カメラパラメーター、点群、シーンフローを同期して出力する構成。これはREADMEに記載された機能説明で、独立した実機検証ではない。

## 目的・背景

- LongCat-Videoの生成事前分布とDepth Anything 3（DA3）の幾何表現を、潜在からトークンへの接続モジュールで結合する。学習は、DA3特徴からのシーンフロー学習、Wan VAE潜在とDA3特徴の接続・幾何ラベル等による調整、幾何デコーダーを使った動画DiTのLoRA適応の3段階。

## 依存関係

- READMEでは、Python 3.10以上、互換性のあるPyTorch・torchvision・CUDA環境を案内。推奨する基盤モデル類としてLongCat-Video、Depth Anything 3、Wan 2.1 VAEの重みを別途用意する。TensorFlow/TFDS、Open3D、pycolmap、DeepSpeed、gsplatは用途に応じた任意依存として記載されている。

## 実行条件

- 統合環境の例はPython 3.10、PyTorch 2.6.0+cu124。README記載のインストール手順はrequirements.txtの導入、Depth-Anything-3とDiffSynth-Studioのeditable install、PYTHONPATH設定。推論にはPlan4DのStitched_Decoder.pthとVDM_LoRA.safetensorsに加え、LongCat、DA3、Wan VAEの対応する基盤重みが必要。メモリ要件は解像度、クリップ長、学習対象パラメーター、分散方式に依存するとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、リポジトリルートで依存関係を導入し、Plan4Dチェックポイント2ファイルと対応する基盤重みを指定レイアウトに配置する。推論の入口はscripts/infer_scene_flow.sh、scripts/infer_stitching.sh、scripts/infer_joint.sh、scripts/infer_pipeline.sh。各入口は--helpに対応し、PYTHON_BINや推論用環境変数で実行環境・重みの場所を指定できる。

## 変更履歴

- 2026-12-28: 初回登録

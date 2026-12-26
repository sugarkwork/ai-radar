---
name: "Krea 2 Turbo"
genre: "image-gen"
url: "https://huggingface.co/krea/Krea-2-Turbo"
model: "krea/Krea-2-Turbo"
license: "other"
downloads: 86023
likes: 2389
created: "2026-06-18"
updated: "2026-07-24"
flags: ["unverified"]
risk_notes: "モデル重みへのアクセスはgatedで、Hugging Faceへのログインとライセンス同意が必要。Community Licenseは適用条件とセーフガード要件を定めているため、利用前にライセンス本文を確認すること。独立した実機検証は行っていない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2132774662287569185"]
fetched_at: "2026-12-26T12:09:33Z"
---

# Krea 2 Turbo

## 出来ること

- 自然言語のプロンプトから画像を生成するテキスト画像生成モデル。公式READMEはTurboを8ステップの蒸留済みチェックポイントと説明し、少ないステップでの推論向けとしている。

## 目的・背景

- Krea 2のTurboチェックポイント。作者の公式READMEはKrea 2を創作・スタイル探索に焦点を当てた画像モデルと説明している。品質・速度に関する説明は作者の記述であり、独立評価として確認したものではない。

## 収録ファイル

- 公式GitHubリポジトリの一覧には、`assets/`、`docs/`、`LICENSE.md`、`README.md`、`autoencoder.py`、`encoder.py`、`inference.py`、`mmdit.py`、`pyproject.toml`、`sampling.py`、`uv.lock` がある。Turboの重み `turbo.safetensors` は別途Hugging Faceのモデルリポジトリから取得する手順で、コードリポジトリ内に同梱されるとは記載されていない。

## 実行条件

- 公式READMEはリポジトリで `uv sync` を実行し、Turboのsafetensorsチェックポイントを取得して `OSS_TURBO` にファイルパスを設定した後、`uv run inference.py` で実行する手順を掲載。Turboの推奨設定は8ステップ、CFG無効、約1k〜2k解像度。モデルページにはDiffusers利用例もあり、必要パッケージとしてdiffusers、transformers、accelerateを示している。重みへのアクセスにはログインとライセンス同意が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例: `uv run inference.py "a fox walking in the snow" --checkpoint oss_turbo --steps 8 --cfg 0.0 --mu 1.15 --width 2048 --height 2048`。プロンプトと幅・高さを用途に応じて設定する。

## 変更履歴

- 2026-12-26: 初回登録

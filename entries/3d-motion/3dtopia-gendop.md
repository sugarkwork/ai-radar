---
name: "GenDoP"
genre: "3d-motion"
url: "https://github.com/3DTopia/GenDoP"
repo: "3DTopia/GenDoP"
license: "Apache-2.0"
stars: 130
forks: 8
open_issues: 2
size_kb: 42334
language: "Python"
created: "2025-04-07"
updated: "2025-12-31"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135495609155301524"]
fetched_at: "2026-12-23T06:52:29.827816+00:00"
---

# GenDoP

## 出来ること

- 公式READMEは、テキスト条件からカメラ軌道を生成する推論例を、motion条件とdirectorial条件に分けて掲載しています。また、テキスト・画像・深度を条件にするRGB-D推論例と、生成された軌道の可視化手順も説明しています。

## 目的・背景

- READMEの説明では、カメラ軌道を離散トークン列として表し、自己回帰モデルで生成します。ICCV 2025の研究として紹介されています。

## 依存関係

- READMEのインストール手順はCUDA対応のPyTorchを前提とし、`requirements.txt` と `flash-attn` の導入を案内しています。可視化にはBlenderと、Blender付属Pythonへの`trimesh`および`matplotlib`のインストールが記載されています。

## 実行条件

- READMEによると、学習ではAmpere世代以上（例: A100）のGPUが必要とされ、推論はV100などの旧世代GPUでも可能ですが遅くなります。環境例はPython 3.10です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリをcloneし、Python 3.10のconda環境を作成・有効化して、`flash-attn` と `requirements.txt` をインストールします。推論は `python eval.py ArAE` にチェックポイント、`--cond_mode 'text'`、`--text` を指定して実行します。RGB-D例では `--cond_mode 'depth+image+text'` と `--image_path`、`--depth_path` も指定します。READMEには3種のチェックポイントへのリンクがあります。

## 変更履歴

- 2026-12-23: 初回登録

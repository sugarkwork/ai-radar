---
name: "Pixal3D"
genre: "3d-motion"
url: "https://github.com/TencentARC/Pixal3D"
repo: "TencentARC/Pixal3D"
license: "MIT"
stars: 2854
language: "Python"
created: "2026-05-10"
updated: "2026-09-01"
forks: 277
open_issues: 27
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 84336
archived: false
flags: ["unverified"]
risk_notes: "READMEの提示内容は途中で終わっており、依存関係・実行条件・ライセンスの全記述やREADME末尾は確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/rS_alonewolf/status/2135310627778293864"]
fetched_at: "2026-12-23T02:15:40.884250+00:00"
---

# Pixal3D

## 出来ること

- 公式READMEは、単一画像から高精細な3Dアセットを生成し、GLBメッシュとして出力する機能を説明しています。また、カメラ情報を含む複数視点画像を使う推論手順も記載しています。詳細や品質の説明はREADMEにある作者側の記述です。

## 目的・背景

- READMEによると、Pixal3Dは画像特徴を3Dへ逆投影してピクセルと3Dの対応を作り、画像からの3D生成を行う手法です。READMEはこの方法が高い再構成忠実度と詳細な形状・PBRテクスチャを可能にすると説明しています。これらの品質効果は作者側の説明で、独立検証結果ではありません。

## 依存関係

- README記載の導入手順は、まずTRELLIS.2のインストールガイドに従い、その後 `pip install -r requirements.txt`、`natten==0.21.0` の導入、指定URLの `utils3d` wheel導入を行うものです。完全な依存一覧は提示されたREADME抜粋から確認できません。

## 実行条件

- READMEは、natten導入時に利用環境に合うCUDAアーキテクチャとビルドワーカー数を設定するよう記載しています。Hugging Face Spaces向け `requirements-hfdemo.txt` はHシリーズGPU向けで、他アーキテクチャには互換でない場合があるとの注意もあります。具体的な対応OS、GPU要件、必要VRAMは提示箇所から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入後、単一画像から出力する例は `python inference.py --image assets/images/0_img.png --output ./output.glb` です。VRAM使用量を抑えるオプションは `--low_vram`。flash_attnがない場合は `ATTN_BACKEND=sdpa` を指定する例があります。複数視点では `python inference_mv.py --views_dir <視点画像ディレクトリ> --output ./output_mv.glb` を使い、ディレクトリに各画像とカメラ情報を記述した `transforms.json` を置くとREADMEにあります。手順は公式READMEに基づきますが、実機での実行・再現性は未確認です。

## 変更履歴

- 2026-12-23: 初回登録

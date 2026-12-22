---
name: "InstructPix2Pix"
genre: "image-gen"
url: "https://github.com/timothybrooks/instruct-pix2pix"
repo: "timothybrooks/instruct-pix2pix"
stars: 6881
forks: 570
open_issues: 79
size_kb: 17715
language: "Python"
created: "2023-01-09"
updated: "2024-03-03"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xclayo/status/2135013039644496187"]
fetched_at: "2026-12-22T07:46:44.523322+00:00"
---

# InstructPix2Pix

## 出来ること

- 画像と編集指示を入力して編集画像を生成するモデルです。公式READMEには、CLIでの単一画像編集とGradioアプリの起動方法があります。

## 目的・背景

- 画像編集指示に従うモデルとして、Stable Diffusionを基にしたPyTorch実装を公開しています。

## 依存関係

- READMEにはconda環境ファイルによる依存関係の導入手順があります。詳細なパッケージ一覧はこの確認資料からは特定していません。

## 実行条件

- READMEは、記載の手順を18GB超のVRAMを持つGPUでテストしたと説明しています。GPUがない場合は既定設定の変更が必要になる場合があるとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `conda env create -f environment.yaml`、`conda activate ip2p`、`bash scripts/download_checkpoints.sh` を実行します。続けて `python edit_cli.py --input imgs/example.jpg --output imgs/output.jpg --edit "turn him into a cyborg"` で単一画像を編集できます。対話型アプリは `python edit_app.py` で起動します。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "SPAR3D"
genre: "3d-motion"
url: "https://github.com/Stability-AI/stable-point-aware-3d"
repo: "Stability-AI/stable-point-aware-3d"
license: "unknown"
stars: 1103
language: "Python"
created: "2024-12-03"
updated: "2025-05-05"
forks: 111
open_issues: 39
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 29153
archived: false
flags: ["unverified"]
risk_notes: "投稿が述べる推論時間約0.7秒、GLBのUV展開、点群予測でカメラから見えない部分を推定する詳細は、添付READMEでは確認できない。READMEの手動推論欄は単一画像入力で約6GB VRAM、低VRAM欄は既定で10.5GB・低VRAMモードで約7GBと記載しており、条件の違いは説明されていない。リポジトリのライセンスも確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2133789364421333060"]
fetched_at: "2026-12-24T10:46:50.345044+00:00"
---

# SPAR3D

## 出来ること

- 単一画像から3Dメッシュを再構成し、点群を使ってメッシュの品質を改善する公式コードベース。点群は外部ツールまたは付属のGradioデモで編集できる。手動推論はGLBを出力し、テクスチャ解像度とリメッシュ方式（なし、三角形、四角形）を指定できる。

## 目的・背景

- Stable Fast 3Dを基に、点群を条件に加えてメッシュの背面を改善する設計。READMEは点群を画像から生成でき、欠けた背面の詳細を修正できると説明している。

## 依存関係

- PyTorchをプラットフォームに合わせてインストールし、setuptools 69.5.1とwheelを用意してからrequirements.txtをインストールする。リメッシュにはrequirements-remesh.txt、Gradioデモにはrequirements-demo.txtが追加で必要。

## 実行条件

- Python 3.8以上（PyTorchの版によっては3.9超）が必要。CUDAまたはMPSは任意。Windowsは実験的対応でVisual Studio 2022が必要。MacのMPS対応は実験的でOSX 15.2以降。モデル利用にはHugging Faceでのアクセス申請、read権限トークンの作成、huggingface-cli loginが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 依存関係をインストールし、Hugging Faceのアクセス申請とログインを済ませてから `python run.py demo_files/examples/fish.png --output-dir output/` を実行する。出力先にGLBが保存される。複数画像を指定でき、`--texture-resolution` と `--remesh_option` で出力設定を指定できる。

## 変更履歴

- 2026-12-24: 初回登録

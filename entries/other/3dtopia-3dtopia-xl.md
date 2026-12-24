---
name: "3DTopia-XL"
genre: "other"
url: "https://github.com/3DTopia/3DTopia-XL"
repo: "3DTopia/3DTopia-XL"
stars: 1049
forks: 40
open_issues: 6
size_kb: 75830
language: "Python"
created: "2024-07-31"
updated: "2025-07-14"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2135993886397108328"]
fetched_at: "2026-12-24T07:18:40.675032+00:00"
---

# 3DTopia-XL

## 出来ること

- 単一画像またはテキストから、滑らかな形状とPBR素材を持つ3Dアセットを生成できます。推論後にテクスチャ付きメッシュをGLB形式で出力する設定があります。

## 目的・背景

- PrimXというプリミティブベースの表現を使う3D拡散Transformerです。CVPR 2025 Highlightとして紹介されています。

## 依存関係

- README記載の環境構築ではPython 3.9、PyTorch 2.1.2、torchvision 0.16.2、torchaudio 2.1.2、CUDA 11.8、xformers、requirements.txt記載の依存関係、およびinstall.shによるサードパーティライブラリのビルドを使います。

## 実行条件

- READMEには、Gradio UIをローカル起動する方法とCLI推論の方法が記載されています。推論には事前学習済み重みが必要です。単一画像条件付きモデルの重みはHugging Face、テキスト条件付きモデルの重みはGoogle Driveから取得する手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 環境を構築し、必要な事前学習済み重みを用意してから、Gradio UIは `python app.py`、CLI推論は `python inference.py ./configs/inference_dit.yml` で起動します。テキストから生成する場合は `inference_dit_text.yml` に設定を変更し、推論スクリプトの画像エンコード処理をテキストエンコードに変更するとREADMEに記載されています。

## 変更履歴

- 2026-12-24: 初回登録

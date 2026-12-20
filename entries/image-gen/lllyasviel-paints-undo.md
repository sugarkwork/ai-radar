---
name: "Paints-Undo"
genre: "image-gen"
url: "https://github.com/lllyasviel/Paints-UNDO"
repo: "lllyasviel/Paints-UNDO"
license: "Apache-2.0"
stars: 4084
language: "Python"
created: "2024-07-07"
updated: "2025-08-13"
forks: 393
open_issues: 71
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2151
archived: false
flags: ["unverified"]
risk_notes: "作者の説明では推論にNVIDIA GPUのVRAM 24GBでテスト済み、16GBでも動く可能性があり、8GBでは動作しない。これらの環境条件および所要時間は独立検証されていない。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/pirippi/status/2134327071568781459"]
fetched_at: "2026-12-20T08:24:45.040986+00:00"
---

# Paints-Undo

## 出来ること

- 最終画像を入力し、描画操作の巻き戻しを模した画像列を生成する。単一フレームモデルは画像と操作ステップを受け取り1枚を出力し、マルチフレームモデルは2枚の画像から中間16フレームを生成する。READMEの説明では、既定の処理は単一フレームモデルで5〜7枚のキーフレームを推定した後、マルチフレームモデルで補間して動画にする。これらはREADMEに記載された機能説明であり、独立実測ではない。

## 目的・背景

- デジタル絵画における人間の描画行動をモデル化し、将来のAIモデルが作画者の需要に合うことを目指すプロジェクト。

## 依存関係

- READMEのセットアップ手順では、Python 3.10のconda環境を作成し、xformersとrequirements.txt記載の依存関係をインストールする。

## 実行条件

- README記載の起動方法はローカル環境で `python gradio_app.py` を実行すること。作者はNVIDIA 4090および3090 TiのVRAM 24GBで推論をテストしたと記載し、16GBでも動く可能性、8GBでは動かないとの見解を述べている。1画像あたり約5〜10分という所要時間や典型的な出力サイズ・長さも作者の説明で、独立検証はされていない。

対応言語: 自然言語の対応範囲はREADMEで確認できない。単一フレームモデルの入力画像プロンプトは、リポジトリ内のWD14 taggerで生成するようREADMEが推奨しており、人手で書いたプロンプトはテストされていない。（出典: https://github.com/lllyasviel/Paints-UNDO）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/lllyasviel/Paints-UNDO.git`、`cd Paints-UNDO`、`conda create -n paints_undo python=3.10`、`conda activate paints_undo`、`pip install xformers`、`pip install -r requirements.txt`、`python gradio_app.py`。Gradio UIでは画像をアップロードし、step 1でGenerate prompts、step 2でGenerate Key Frames、step 3でGenerate Videoを順に実行する。

## 変更履歴

- 2026-12-20: 初回登録

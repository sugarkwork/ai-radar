---
name: "Ming-Image"
genre: "image-gen"
url: "https://github.com/inclusionAI/Ming-Image"
repo: "inclusionAI/Ming-Image"
license: "MIT"
stars: 418
language: "Python"
created: "2026-09-17"
updated: "2026-12-30"
forks: 27
open_issues: 11
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 14
size_kb: 79555
archived: false
flags: ["unverified"]
risk_notes: "READMEのモデル機能・作例の記述は作者による説明で、独立した実機検証ではありません。READMEに示された要件はPython 3.10以降、フル推論ではCUDA対応PyTorch、ローカルチェックポイントまたはHugging Face HubのリポジトリIDです。具体的なGPU要件、VRAM、モデル利用条件の全容は、提示されたREADME本文から確認できません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2126224516296974615"]
fetched_at: "2027-01-01T08:14:05.771729+00:00"
---

# Ming-Image

## 出来ること

- 公式READMEによると、Ming-Image-0.2-DesignはUI、インフォグラフィック、ポスター、文字を含む構図などの視覚デザイン生成モデルです。Ming-Image-0.2-Design-Layerは、平面化されたデザインを個別に編集できる透明レイヤーへ分解し、2Dキャラクターのリギング向け分解とバウンディングボックス指定分解にも対応すると説明されています。これらはREADMEにある作者の機能説明であり、独立検証結果ではありません。

## 目的・背景

- READMEでは、視覚デザイン生成と編集可能なレイヤー分解を目的とするモデルファミリーとして紹介されています。0.2 Designと0.2 Design-LayerはいずれもDiT 6Bと記載され、0.1版と同じ推論コードを使うとされています。

## 依存関係

- README記載の実行依存はPython 3.10以降、フルモデル推論用のCUDA対応PyTorch、および依存関係ファイルに記載されたパッケージです。flash_attention_2は任意とされています。

## 実行条件

- ローカルのチェックポイントディレクトリまたはHugging Face HubのリポジトリIDが必要です。READMEはクリーンな環境で `pip install -r requirements.txt` を実行する手順を示しています。GPUの具体的な型番・VRAM要件は提示されたREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README의手順は、Python 3.10以降の環境を用意し、CUDA対応PyTorchを使える状態にしたうえで、リポジトリの `requirements.txt` から依存関係をインストールし、ローカルチェックポイントまたはHugging Face HubのモデルIDを指定して推論する流れです。

## 変更履歴

- 2027-01-01: 初回登録

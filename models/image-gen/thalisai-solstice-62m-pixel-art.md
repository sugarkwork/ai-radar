---
name: "Solstice 62M Pixel Art"
genre: "image-gen"
url: "https://huggingface.co/ThalisAI/solstice-62m-pixel-art"
model: "ThalisAI/solstice-62m-pixel-art"
license: "apache-2.0"
downloads: 2446
likes: 16
created: "2026-12-02"
updated: "2027-01-02"
flags: ["unverified"]
risk_notes: "VRAMの値は資料により範囲が異なる。モデルカードはPrism使用時に1.0〜1.4GB、拡張READMEはSolstice + Prism 60Mの例で0.6〜2.2GB、例ごとの測定ピークとして1GBを掲載している。いずれも開発元資料の記載で、環境やワークフローにより変わる。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/twryunosuke/status/2138838321761841282"]
fetched_at: "2027-01-02T03:04:25Z"
---

# Solstice 62M Pixel Art

## 出来ること

- 32×32 RGBAのピクセルアートスプライトを生成する画像モデル。公式の別配布ComfyUI拡張 Pixel Art Nodes は、モデル用サンプラーに加えてタイルセット、領域グリッド、アウトペイント、プロンプトブレンド、パレット、編集などのノードを提供する。拡張READMEは作例画像を検証済み出力と説明している。歩行サイクルなどの手法はモデルカードの技術資料で紹介されている。

## 目的・背景

- ゲーム用などの小さなピクセルアート素材を32×32グリッド上で直接生成する用途に特化。公式モデル資料は、モデルが32×32 RGBA画素を直接扱い、潜在空間やオートエンコーダーを使わない構成と説明している。

## 収録ファイル

- モデルカードのFiles欄には、PyTorch/Safetensors、ONNX等のモデル重みと設定・コード類が掲載されている。ComfyUI拡張本体は別の公式GitHubリポジトリで配布され、モデル重みは同梱せず初回利用時に取得する方式。

## 実行条件

- ComfyUIまたは公式リポジトリのPythonスクリプトで利用できる。ComfyUI拡張READMEは、ComfyUI用Python環境でrequirements.txtをインストールして再起動する手順を記載。Solstice推論には対応するSolstice Prism系またはT5Gemma-2b系テキストエンコーダーを使う。T5Gemma-2bはHugging Faceログインが必要な選択肢として案内され、Prism 60Mはゲートなしとされる。GPUメモリはエンコーダーやワークフローで変わり、拡張READMEの例ではPrism使用時1GB、T5Gemma-2b fp8使用時4GBの測定ピークが掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUIではPixel Art Nodesを導入して再起動し、Pixel Art Modelでモデルを選び、Pixel Art Text Encoder Loaderでテキストエンコーダーを設定する。Pixel Art Text EncodeのconditioningとモデルをPixel Art Samplerへ接続する。既定の新規ノードはSolstice 62M 1.0のTurbo 20-step。初回実行時に必要な重みを取得する。LoRAを使う場合は対応ファイルをComfyUI/models/loras/に置き、Pixel Art LoRAノードをモデル直後に接続してトリガー語をプロンプトに含める。

## 変更履歴

- 2027-01-02: 初回登録

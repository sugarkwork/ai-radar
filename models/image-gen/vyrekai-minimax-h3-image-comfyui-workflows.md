---
name: "MiniMax H3 Image ComfyUI workflows (vyrekai)"
genre: "image-gen"
url: "https://huggingface.co/vyrekai/minimax-h3-image-comfyui-workflows"
model: "vyrekai/minimax-h3-image-comfyui-workflows"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "8 GB環境での動作、速度、VRAM使用量、および16 GB環境との画像一致は配布者のREADMEにある報告であり、独立した実機検証は未確認。"
downloads: 0
likes: 100
created: "2026-11-14"
updated: "2026-11-15"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Machinedelusion/status/2122375896506183768"]
fetched_at: "2026-12-22T06:08:52Z"
---

# MiniMax H3 Image ComfyUI workflows (vyrekai)

## 出来ること

- MiniMax H3 Imageを使うComfyUIワークフロー。テキストからの画像生成と参照画像を使った編集に対応すると配布元READMEは説明している。8、12、16 GB VRAM向けの各版があり、READMEでは全版が最大16 MPの出力を想定している。

## 目的・背景

- VRAM容量に応じたワークフローを用意し、モデルをRAMに保持してVRAMへ分割転送する構成により、8 GBカードでも高解像度生成を行うことを目的としている、と配布元は説明している。

## 収録ファイル

- READMEによると、8、12、16 GB VRAM向けのComfyUIワークフローJSONと、例画像、プロンプトガイドを収録。8 GB構成は画像モデル、テキストエンコーダー、VAEの3ファイルを使い、プロンプトアップサンプラーは不要としている。

## 実行条件

- 配布元README記載の8 GB構成の条件は、NVIDIA GPU（8 GB VRAM）、システムRAM 24 GB以上（32 GB推奨）、SSDに約38 GBの空き容量、MiniMax H3ノードを内蔵した最近のComfyUI。カスタムノードは不要と記載。配布者はRTX 5070 Tiを8 GB相当に制限して測定したとし、16 MPテキスト画像生成を約1分、最大VRAM使用量を3.7 GBと報告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの案内では、VRAMに合うJSONをComfyUIへ読み込み、必要なモデルファイルを所定のモデルフォルダーに配置して実行する。ワークフローには解像度比率とfull/draftの選択、参照画像スロット、サンプラー設定が含まれる。8 GB版はVAE tiled decode（512）を使う。

## 変更履歴

- 2026-12-22: 初回登録

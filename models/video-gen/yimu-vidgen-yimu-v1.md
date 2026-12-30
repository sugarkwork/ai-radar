---
name: "YiMu-v1"
genre: "video-gen"
url: "https://huggingface.co/YiMu-VidGen/YiMu-v1"
model: "YiMu-VidGen/YiMu-v1"
license: "other"
flags: ["unverified"]
risk_notes: "公式READMEは3つのチェックポイントに約140 GiBの容量を案内しているが、GPUメモリ要件は記載していない。論文のリアルタイム性能は8-way並列処理と低精度推論を用いた著者報告で、単一GPUでの動作は確認されていない。"
downloads: 0
likes: 62
created: "2026-12-18"
updated: "2026-12-30"
type: "model"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/mapte_fireball/status/2138186689289892131"]
fetched_at: "2026-12-30T15:54:24Z"
---

# YiMu-v1

## 出来ること

- 参照画像、声の参照音声、テキスト指示から、音声と同期したアバター動画を生成するLoRA。公式READMEは、声の特徴、発話、身体動作、物体との相互作用、生成中のシーン編集を指示できると説明している。README掲載の例では60秒動画を生成する。

## 目的・背景

- YiMu v1はインタラクティブな音声・動画アバター生成を目的とするモデル。公式READMEによると、MiniMax-H3 Ref2VAベースモデルとPika H3 Flex Ref2VA LoRAに、YiMu v1 LoRAを組み合わせて使用する。

## 収録ファイル

- 対象のHugging FaceページはYiMu v1 LoRAの配布先。公式READMEでは重みファイルを weights/YiMu-v1/adapter.safetensors に配置する手順を示している。

## 実行条件

- 公式READMEのローカル推論条件はPython 3.12、Linux、CUDA 12.6対応のNVIDIAドライバー。PyTorch 2.12.0とtorchvision 0.27.0をcu126の配布元から導入し、requirements.txtの依存関係をインストールする。3つのチェックポイント用に約140 GiBが必要。GPUメモリ要件はREADMEに記載なし。コードはApache 2.0、ベースモデルと両LoRAはMiniMax H3 Community License Agreementの対象と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順では、参照画像 ref_image.png、参照音声 ref_audio.wav、指示を記述した ref_text.json を入力フォルダーに置き、bash run.sh <入力フォルダー> <出力ファイル> を実行する。60秒の同梱例は bash run.sh example/ref.json showcase.mp4 --seed 42。

## 変更履歴

- 2026-12-30: 初回登録

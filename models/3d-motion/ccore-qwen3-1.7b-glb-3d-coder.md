---
name: "CCORE GLB-3D-Coder 1.7B"
genre: "3d-motion"
url: "https://huggingface.co/ccore/Qwen3-1.7B-GLB-3D-Coder"
model: "ccore/Qwen3-1.7B-GLB-3D-Coder"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "Reddit投稿ではearly test checkpointで一部プロンプトの再試行が必要と作者が述べているが、現在のモデルカードはfinal checkpointと記載している。投稿後に更新されたチェックポイントを対象とする。モデルの出力品質やGLBの実用性は独立検証していない。"
downloads: 8357
likes: 28
created: "2026-11-11"
updated: "2026-11-13"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2120820406701478042"]
fetched_at: "2026-12-15T07:50:00Z"
---

# CCORE GLB-3D-Coder 1.7B

## 出来ること

- 作者の説明では、自然言語で3Dアセットを指定すると、インタラクティブなプレビューとGLB書き出しボタンを含むThree.jsのHTMLを生成する。生成したGLBをGodotなどの3Dエディタに取り込む用途。出力品質やエディタ上での利用可能性は独立検証していない。

## 目的・背景

- 作者は、限られたVRAMまたは専用GPUのない環境でも試せる小型モデルを目指し、Qwen3-1.7BをCCORE GLB datasetでファインチューニングしたと説明している。Q8_0は約1.83 GBで、作者推奨のローカル試用開始点。生成速度はハードウェア、実行環境、コンテキスト長、生成コード量に依存する。

## 収録ファイル

- モデルカードにはGGUFのQ4_K_M（約1.11 GB）、Q8_0（約1.83 GB）、F16（約3.45 GB）と、Transformers用FP16 Safetensors、設定ファイル、tokenizerが記載されている。作者はQ4_K_Mの出力品質がF16およびQ8_0より大きく低かったと報告している。

## 実行条件

- モデルカードはQwen3対応ランタイムとしてllama.cppまたはLM Studioを例示する。必要なハードウェア、OS、VRAMの最低値は明記されていない。Q8_0をCPUまたは低VRAM環境向けの開始点として作者が推奨しているが、動作環境は個別に確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の手順：1. GGUFをllama.cppまたはLM StudioなどのQwen3対応ランタイムに読み込む。2. モデルカード記載のsystem promptを使い、作りたいアセットを入力する。3. 出力されたHTMLをファイルに保存し、ブラウザで開く。4. Export GLBをクリックし、ダウンロードしたアセットを3Dエディタで開く。推奨samplingはtemperature 0.8、top_k 40、top_p 0.95、min_p 0.0、repeat penalty 1.0。作者記載のsystem promptは「Create game assets for the Godot editor, which uses GLB files. Create whatever the user requests as a good-quality low-poly asset using only Three.js in one complete standalone HTML file. The HTML must show the asset and include an Export GLB button that downloads a working GLB. If the requested asset needs animation, add it and include the animation in the exported GLB; otherwise make it static.」。

## 変更履歴

- 2026-12-15: 初回登録

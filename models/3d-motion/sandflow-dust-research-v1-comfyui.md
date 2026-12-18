---
name: "Dust for ComfyUI (dust-research-v1-comfyui)"
genre: "3d-motion"
url: "https://huggingface.co/Sandflow/dust-research-v1-comfyui"
model: "Sandflow/dust-research-v1-comfyui"
license: "cc-by-nc-4.0"
flags: ["unverified"]
risk_notes: "Hugging Faceのモデルカードではテキスト入力例を英語として説明している。ComfyUI拡張READMEは任意言語のアイデアをローカルLLMで書き換える経路を記載するが、日本語をDustへ直接入力した場合の対応は確認できない。"
downloads: 0
likes: 35
created: "2026-12-11"
updated: "2026-12-15"
type: "model"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/SD_Tutorial/status/2133591604221153443"]
fetched_at: "2026-12-18T10:18:52Z"
---

# Dust for ComfyUI (dust-research-v1-comfyui)

## 出来ること

- Sandflowのモデルカードによると、画像またはテキストから、オブジェクトを組み立てる編集可能なSand3D Pythonプログラムを生成するモデル。ComfyUI用の単一ファイル形式で、対応するノードパックからプログラムを実行してGLBを得る。モデルカードは2B・4B・9Bを掲載している。

## 目的・背景

- モデルカードでは、メッシュを直接出力する代わりに、部品ごとのSand3Dプログラムを生成し、数値を変更してバリエーションを作れる方式として説明されている。性能や用途に関する評価は配布者の説明であり、ここで独立に検証していない。

## 収録ファイル

- モデルカードの`text_encoders/`に2B・4B・9Bの重みが掲載されている。例として9B int8は9.5 GB、4B int8は4.6 GB、2B bf16は4.4 GB。量子化ファイルがbf16に近いスコアという記述はSandflowによるベンチマーク主張。重みのライセンスはCC BY-NC 4.0。

## 実行条件

- モデルカード記載の条件はComfyUI 0.47.0以降、ComfyUI用Dustノードパック、およびモデルファイルを`ComfyUI/models/text_encoders/`に配置すること。ノードパックREADMEによるとシステムRAM 32 GB、GPU別のVRAM目安があり、初回のSand3D Execute実行時にインターネット接続が必要。Linuxで完全な隔離を行うにはbubblewrapが必要で、WindowsではVisual C++ Redistributable x64が必要。macOSは未テストとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順: 1) ComfyUI 0.47.0以降にSandflowのcomfyui-dustノードパックを導入する。2) このリポジトリの重みファイルを`ComfyUI/models/text_encoders/`へ置く。3) ComfyUIを再起動し、Browse Templates → Extensions → comfyui_dust → dust_image_to_glbを開いて画像を読み込み、Runする。テキスト入力の場合はdust_text_to_glbテンプレートを使う。モデルカードはテキストと画像を同時に使わないよう案内し、画像は明るい無地背景に単体を写したもの、最大4視点を推奨している。テキスト例は英語で形状を記述する形式。ノードパックREADMEは、任意言語のアイデアをローカルLLMで書き換えるテンプレートも案内している。これらは配布者の手順で、実用・再現性は未確認。

## 変更履歴

- 2026-12-18: 初回登録

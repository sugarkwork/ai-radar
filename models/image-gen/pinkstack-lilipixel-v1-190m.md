---
name: "LiliPixel-V1-190M"
genre: "image-gen"
url: "https://huggingface.co/Pinkstack/LiliPixel-V1-190M"
model: "Pinkstack/LiliPixel-V1-190M"
license: "openmdw-1.1"
flags: ["unverified"]
risk_notes: "作者のモデルカードではBF16推論に約1GBのメモリと説明。別途ダウンロードされるテキストエンコーダーやバッチサイズを含む総メモリ使用量は不明。"
downloads: 1467
likes: 78
created: "2026-11-19"
updated: "2026-12-03"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2123610404601655807"]
fetched_at: "2026-12-25T08:12:00Z"
---

# LiliPixel-V1-190M

## 出来ること

- テキストから16×16、32×32、64×64のピクセルアートを生成。16・32pxは透過スプライト、64pxはRGBの場面画像に対応。64pxではプロンプト先頭に realistic photo, を付けるモードもある。作者は複雑な場面や多くの対象、文字生成に制約があると説明している。

## 目的・背景

- 作者がスクラッチから学習した約191Mパラメータの拡散Transformer。画像と説明文のトークンを単一系列で処理し、固定の Voyage 4 nano をテキストエンコーダーに使う。ゲーム用の小さなスプライトやアイコンの生成に利用できる。

## 収録ファイル

- Hugging FaceでSafetensors形式のEMA重みを配布。モデルカードにはカスタムDiffusersパイプラインとComfyUI用の comfyui-workflow/ComfyUI_LiliPixel.py、LiliPixel_V1.json の導入手順がある。テキストエンコーダーの重みは別途取得される。

## 実行条件

- Python、PyTorch、Diffusers、Transformers 4.56以上、Accelerate。公式例はCUDAとBF16を使用。カスタムコードの読み込みに trust_remote_code=True が必要で、初回取得にはネット接続が必要。ComfyUI標準のチェックポイントローダーでは開けず、専用ノードを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式例では DiffusionPipeline.from_pretrained にモデルID、custom_pipeline、trust_remote_code=True、torch_dtype=torch.bfloat16 を指定してCUDAへ配置する。16・32pxでは対象の説明に , transparent background を付ける。高さと幅を同じ対応解像度に設定し、30ステップを目安に生成する。64pxは50ステップが推奨される。ComfyUIでは専用Pythonファイルを custom_nodes に置き、依存関係を導入して再起動後、JSONワークフローを読み込む。作者は複数シードで生成して選ぶ方法を推奨している。

## 変更履歴

- 2026-12-25: 初回登録

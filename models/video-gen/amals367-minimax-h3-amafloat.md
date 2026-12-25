---
name: "MiniMax-H3-AmaFloat"
genre: "video-gen"
url: "https://huggingface.co/AmaLS367/MiniMax-H3-AmaFloat"
model: "AmaLS367/MiniMax-H3-AmaFloat"
license: "other"
flags: ["unverified"]
risk_notes: "作者の比較結果は独立実測ではない。27.9%の削減はデノイズ中のピークVRAM（70.0→50.5 GB）に限定される。VAEをGPUに置くDiffusers例のピークは56.8 GB。24 GB A10ではシステムRAMからの転送を利用しており、GPUだけに収まることを意味しない。"
downloads: 0
likes: 5
created: "2026-12-24"
updated: "2026-12-24"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2136224891947102635"]
fetched_at: "2026-12-25T01:55:08Z"
---

# MiniMax-H3-AmaFloat

## 出来ること

- MiniMax H3のテキスト・先頭／末尾フレームからの音声付き動画生成用Transformerを、可逆圧縮した重みで実行できる。ComfyUI版とDiffusers版の2形式を配布。作者は両形式の全テンソルを復元して元の重みと一致したと報告している。Ref2VA用の重みは含まれない。

## 目的・背景

- BF16の重みを圧縮状態で保持し、計算直前に復元してVRAM使用量と保存容量を抑える。作者のA100 80 GBでの比較では、Transformer重みのVRAMが66.4→47.0 GB、デノイズ中のピークが70.0→50.5 GB。1ステップは7.18→7.28秒。960×544、124フレーム、49ステップ、同一プロンプト・seedの比較で映像と音声が一致したと報告している。配布容量は46.0 GB、元の形式より30.6%小さい。

## 収録ファイル

- ComfyUI用 minimax_h3_fl2va_bf16.amaf.safetensors とDiffusers用 transformer.amaf.safetensors。両者は同じ重みの異なる配置で、使用環境に応じて片方を選ぶ。manifest.jsonには元ファイルのハッシュとリビジョンを記載。テキストエンコーダーと映像・音声VAEは別途必要。

## 実行条件

- モデルカードではWindowsまたはLinux、NVIDIA GPU、ドライバー550以降を指定。Diffusers例はCUDA版PyTorchとAmaFloatの専用wheelを使用し、約75 GBのシステムRAMを想定。別途必要なエンコーダー・VAE等は約78 GB。48 GB未満のVRAMではComfyUI版が圧縮重みをRAMに置いて転送する。MiniMax H3のライセンスはEU、英国、韓国、米国を対象地域から除外。商用製品・サービスの年間売上が2,000万米ドルを超える場合は別途書面許可が必要。利用規定と再配布条件も適用される。

対応言語: 基盤モデルMiniMax H3の音声対話生成について公式資料が安定対応とする言語。アラビア語、中国語、英語、フランス語、ドイツ語、イタリア語、日本語、韓国語、ポルトガル語、ロシア語、スペイン語。圧縮版固有の言語評価は未記載。（出典: https://huggingface.co/MiniMaxAI/MiniMax-H3）
日本語対応: 基盤モデルの音声対話生成で日本語を安定対応言語として明記。圧縮版での日本語生成品質は個別未確認。（出典: https://huggingface.co/MiniMaxAI/MiniMax-H3）

## 使い方

- ComfyUIでは公式AmaFloatノードを導入し、圧縮ファイルを models/diffusion_models/ に配置する。モデルカード指定のQwen3-VLテキストエンコーダーを models/text_encoders/、映像・音声VAEを models/vae/ に配置し、H3ワークフローの Load Diffusion Model を AmaFloat Load Compressed Model に置き換える。Diffusersではモデルカード指定の依存パッケージとOS別wheelを導入し、掲載例の amafloat.load で圧縮Transformerを読み込む。標準ローダーは圧縮ファイルを直接読めない。

## 変更履歴

- 2026-12-25: 初回登録

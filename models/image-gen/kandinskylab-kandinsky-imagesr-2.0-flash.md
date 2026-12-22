---
name: "Kandinsky ImageSR 2.0 Flash"
genre: "image-gen"
url: "https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-Flash"
model: "kandinskylab/Kandinsky-ImageSR-2.0-Flash"
license: "mit"
downloads: 294
likes: 12
created: "2026-12-18"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134793231904968964"]
fetched_at: "2026-12-21T11:56:00Z"
---

# Kandinsky ImageSR 2.0 Flash

## 出来ること

- 作者の説明では、画像を1ステップで処理する2Bパラメータの超解像モデル。プロンプト不要で、同じ重みを使って等倍の画像改善、2倍・4倍の拡大に対応する。Creativityは0〜8、既定値は4。低い値は文字などの細部を保持したい場合に推奨されている。

## 目的・背景

- 作者は軽量化したTransformerと共有潜在グリッドを用いて処理を高速化している。公式測定ではH100 80GB、1024²→4096²、BF16、Creativity 4で従来4B＋FLUX VAEが7.98秒、Flash＋FLUX VAEが4.58秒、Flash＋TAEF1が0.88秒。最大9.02倍は丸め前の時間に基づく。3回のウォームアップ後測定の中央値で、モデル読み込みとPNG保存を除く。TAEF1は色や質感を変える可能性がある。

## 収録ファイル

- Hugging Faceの対象リポジトリはBF16のSafetensorsモデル。公式カードはベンチマークJSONへのリンクも提供する。GGUF版やConvRot版は別リポジトリ。TAEF1は任意の別ダウンロード。モデルはMIT、同梱FLUX.1-schnell VAEはApache 2.0。

## 実行条件

- 公式手順はCUDA対応PyTorchとBF16対応環境を指定。高速な近傍AttentionにはPyTorch・CUDAに合うNATTENを使用し、未導入時は低速なPyTorch実装にフォールバックする。Flashは単一デバイスを使用し、DiTコンパイルは無効、Attentionはnativeを指定。OS全般の対応範囲は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードの手順に従い、CUDA対応PyTorchを用意してから公式GitHubのkandinsky-image-srをインストールする。KandinskyImageSRPipeline.from_pretrained("kandinskylab/Kandinsky-ImageSR-2.0-Flash", dtype=torch.bfloat16).to("cuda") で読み込み、pipe("input.png", upscale_factor=4, creativity=4).images[0].save("output.png") で保存する。任意でpipe.use_taef1()を呼ぶとプレビュー用の軽量VAEに切り替わる。ComfyUIでは公式ノード0.2.0以降の例を使用し、modelに対象IDを指定、transformer_weightsは空欄にする。実機での実用性・再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録

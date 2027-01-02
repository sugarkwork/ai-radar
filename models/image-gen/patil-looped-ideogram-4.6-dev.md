---
name: "Looped Ideogram 4.6 dev"
genre: "image-gen"
url: "https://huggingface.co/Patil/looped-ideogram-4.6-dev"
model: "Patil/looped-ideogram-4.6-dev"
license: "other"
downloads: 0
likes: 6
created: "2026-12-27"
updated: "2026-12-28"
flags: ["unverified"]
risk_notes: "作者の報告値では、NVIDIA A10 24GBで1024×1024生成は29秒、同サイズの編集は35秒、2048×2048生成は1.8分。元投稿の17秒・23秒・90秒とは一致しないため、本文ではモデルカードの値を採用。評価は400プロンプト・19サイズの自動スコアで、人による評価は未実施。6指標中3指標は5ポイント以上の低下を排除できたとされ、残る3指標は未確定。A10での4096×4096生成と、複数または異なるサイズの参照画像を使う編集は未試験。利用条件はIdeogram Non-Commercial Model Agreementに従う。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2137515830342750348"]
fetched_at: "2027-01-01T23:59:17Z"
---

# Looped Ideogram 4.6 dev

## 出来ること

- テキストからの画像生成と画像編集に対応する派生モデル。モデルカードは256 pxから4096×4096までのサイズを挙げている。作者の自動評価は400プロンプト・19サイズ。6指標中3指標では、95%区間により5ポイント以上の低下を排除できたと説明し、残る3指標は未確定としている。人による評価は未実施。

## 目的・背景

- 作者の説明では、Ideogram 4.6 devの34 Transformerブロック中1〜13を、共有重みのブロック1個を13回実行する構造に置き換え、各反復にrank-512の補正を持たせる。作者はbf16時のパラメータ数を9.28Bから6.75B、重み容量を18.6GBから13.5GBと報告している。各ステップの処理ブロック数は34のままなので、目的は高速化ではなく省メモリ化と説明されている。

## 収録ファイル

- Hugging Faceリポジトリにはループ化したTransformerが含まれる。テキストエンコーダとVAEは元のIdeogram 4.6 devモデルから取得する構成で、モデルカードは元モデルのライセンスへの同意とHugging Face認証が必要としている。

## 実行条件

- モデルカードの作者報告では、NVIDIA A10 24GBでCPU offloadとVAE tilingを使い、非量子化状態で2048×2048まで試験。4096×4096はA10では未試験で、NVIDIA H100 80GBで試験したとされる。推論例はPyTorch、bfloat16、CUDAを使う。重みの利用条件はIdeogram Non-Commercial Model Agreement。モデルカードは非商用利用と、年商100万米ドル未満の組織に対する限定的な商用利用を説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載の例では、`pip install git+https://github.com/Tanmaypatil123/looped-diffusion`で推論コードを導入し、`LoopedDiffusionPipeline.from_pretrained("Patil/looped-ideogram-4.6-dev", torch_dtype=torch.bfloat16)`で読み込む。24GB GPU向けの例では`enable_model_cpu_offload()`と`enable_vae_tiling()`を使う。元モデルのライセンスに同意し、`hf auth login`で認証する必要がある。

## 変更履歴

- 2027-01-02: 初回登録

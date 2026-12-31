---
name: "RadixArk/MAGI-2-INT4（MAGI-2 GPTQ INT4）"
genre: "video-gen"
url: "https://huggingface.co/RadixArk/MAGI-2-INT4"
model: "RadixArk/MAGI-2-INT4"
license: "other"
downloads: 0
likes: 6
created: "2026-12-28"
updated: "2026-12-30"
flags: ["unverified"]
risk_notes: "商用利用は営利組織内の評価・研究開発、生成物の商用利用、無償のホステッド推論も含め別途書面許諾が必要。モデルまたは出力を他のAIモデルの開発・改善に使う場合も事前の個別書面許諾が必要。補助コンポーネントはそれぞれ別ライセンス。カード記載の単一GPU値は、キャッシュ済み重みと以前のprefetchビルドによる作者報告で、現行環境での再現性は未確認。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ahab_developer/status/2138164840200049047"]
fetched_at: "2026-12-31T21:02:55+00:00"
---

# RadixArk/MAGI-2-INT4（MAGI-2 GPTQ INT4）

## 出来ること

- MAGI-2のGPTQ INT4量子化版。元モデルはテキスト、先頭フレーム画像、または参照画像・動画・音声を条件に、映像と同期音声を生成するモデル。モデルカードはV1重みを使った720p・音声付き生成例を掲載し、4基のH200、FlashAttention、16 denoising steps、Cache-DiT無効という条件を記載している。

## 目的・背景

- RadixArkによるSand AI MAGI-2の非公式変更版で、モデルカード上の用途表記はprivate evaluation。MoE専門家重みをGPTQ INT4化し、非量子化のBF16重みより小さいチェックポイントとしてSGLang経由で利用する構成。元モデルとは別の配布物であり、作者はSand AIの推奨を意味しないと明記している。

## 収録ファイル

- V1は482B Base transformerのGPTQ量子化MoE専門家重みを含む。モデルカードによると、41 shardとindexの合計は約291 GB（271 GiB）。専門家重みはasymmetric group size 64のpacked INT4で、scaleとzero pointを含む。dense tensorは値を変更せず再梱包したと記載。別途、text_encoder、vae、ear_vae、turbo_vaeなどの補助チェックポイントが必要で、それぞれ個別ライセンスに従う。

## 実行条件

- モデルカードはSGLang、NVIDIA CUDA、GPTQ INT4 tierを使う手順を案内し、GPTQ INT4 loaderの対象としてNVIDIA Hopper（SM90）とRTX Blackwell（SM120）を挙げている。モデルカードの作者報告では、RTX 5090単体で5秒・720p・音声付き生成時のピークVRAM 28.45 GiB、RTX PRO 6000 Blackwell単体で69.51 GiB。測定はキャッシュ済み重みを使った以前のprefetch build。カードはBase checkpointを271 GiBのNVMeに置く構成も案内し、host RAMが重みをキャッシュできない場合に読み直しで遅くなる可能性を記載。現行環境での実機再現は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのV1手順では、配布物のルートからMODEL_PATHを`$PWD/v1/MAGI-2-int4`に設定し、`SGLANG_MAGI2_BASE_TIER=gptq_int4`を指定して`base`内の`SHA256SUMS`を検証する。sand-ai/MAGI-2から`audio_latent_stats.safetensors`だけを同じbaseへ取得し、SGLang Cookbookのcheckpoint setupに従ってtext_encoder、vae、ear_vae、turbo_vaeを配置する。生成は`sglang generate --model-path "$MODEL_PATH" --quality high --tp-size 1`を起点とし、`--ulysses-degree`をGPU数に合わせる。カードは単一GPU向けに`--layerwise-prefetch-size experts=1 --pin-cpu-memory false`も指定している。

## 変更履歴

- 2026-12-31: 初回登録

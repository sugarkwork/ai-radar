---
name: "H3-VAE-MT"
genre: "video-gen"
url: "https://huggingface.co/lovartai/H3-VAE-MT"
model: "lovartai/H3-VAE-MT"
license: "other"
downloads: 0
likes: 94
created: "2026-11-20"
updated: "2026-12-19"
flags: []
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/toyxyz3/status/2125498033140122082"]
fetched_at: "2026-12-28T16:42:44Z"
---

# H3-VAE-MT

## 出来ること

- MiniMax-H3を基にした動画・音声VAEです。モデルカードによると、元のlatent空間とモデルインターフェースとの互換性を保つため、エンコーダーを固定し、デコーダーとその入力射影をファインチューニングしています。

## 目的・背景

- 動画・音声のエンコード／デコードを繰り返す場面で品質を保つことを目的としています。モデルカード掲載の評価では、200本のソースクリップに対して10回の連続再構成を行っています。指標はMP4書き出し前に計算したと説明されています。

## 収録ファイル

- モデルリポジトリに動画VAE（`vae`）と音声VAE（`audio_vae`）が含まれます。モデルカードには、これらの重みをMiniMax H3のModel DerivativesとしてMiniMax H3 Community License Agreementで配布すると記載されています。

## 実行条件

- モデルカードはDiffusers、Transformers、Accelerateのインストール例を掲載し、PyTorchを使うコード例を示しています。パイプライン例ではCUDAと`bfloat16`を指定し、Appleデバイス向けに`mps`への切り替えにも触れています。必要メモリ量などの実機要件は記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式Quick Startでは、Diffusersの`AutoencoderKLMiniMaxH3`と`AutoencoderKLMiniMaxH3Audio`を、同リポジトリの`vae`と`audio_vae`サブフォルダーから読み込みます。H3の前処理とlatent正規化を変更しないよう案内されています。モデルカードでは、小さな顔や文字の再現、音声の高周波成分に制約があり、10回を超える反復での性能は確立されていないとしています。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "Looped Qwen3.8-27B"
genre: "coding-agent"
url: "https://huggingface.co/sliderforthewin/Looped-Qwen3.8-27B"
model: "sliderforthewin/Looped-Qwen3.8-27B"
license: "mit"
flags: ["unverified"]
risk_notes: "投稿本文のOpera-1 Pro、Kimi K3.1 Pro、Elo 1119等の主張は、このQwen3.8-27Bモデルカードでは裏付けられない。モデルカードのベンチマーク値は配布者による報告で、独立検証は未確認。"
downloads: 0
likes: 320
created: "2026-11-27"
updated: "2026-12-07"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2130581975488729136"]
fetched_at: "2026-12-28T20:26:27Z"
---

# Looped Qwen3.8-27B

## 出来ること

- 配布者の説明では、Qwen3.8-27Bに小型アダプターを追加し、内部の反復処理で推論・コーディング時の出力トークン削減を狙う。Apple Silicon向けMLX-ServeとNVIDIA CUDA向けvLLMのプラグイン、MTP関連ファイルを掲載。

## 目的・背景

- 配布者は、推論計算の一部を潜在空間内の反復に移し、長い思考トークン列を減らす構成として説明している。効果の数値はモデルカード記載の作者報告であり、評価条件やスイートごとに結果が異なる。

## 収録ファイル

- モデルカードには240 MBのアダプター、810 MBのMTPサイドカー、チェックポイントと設定ファイル、Apple Silicon用mlx-serveプラグイン等が記載されている。

## 実行条件

- モデルカードの手順では、Apple Siliconはmlx-serve v26.11.4以降、CUDAはvLLM v0.34以降を使用。CUDAの例ではBF16向け80 GB以上、FP8向け48 GBまたは2×24 GB GPUに言及。必要な実メモリはモデル・量子化・コンテキスト等に依存するため、配布者の条件を確認すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の例では、Apple Siliconでmlx-serveを用意し、配布者のインストーラーまたはHFのモデル取得手順を使う。CUDA環境ではvllm-looped-qwen38をインストールし、Qwen/Qwen3.8-27Bを指定してvllm serveを起動する。インストール例は外部スクリプトを実行する形式のため、実行前に内容と配布元を確認すること。

## 変更履歴

- 2026-12-28: 初回登録

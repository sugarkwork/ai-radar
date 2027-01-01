---
name: "Basil-1B"
genre: "coding-agent"
url: "https://huggingface.co/Rhine-AI/basil-1b"
model: "Rhine-AI/basil-1b"
license: "apache-2.0"
downloads: 4149
likes: 78
created: "2026-12-08"
updated: "2026-12-29"
flags: ["unverified"]
risk_notes: "ベンチマーク精度・速度は配布者が記載した測定結果で、独立した再測定は確認していない。H200での記載値を他の環境に一般化できるかは不明。"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/crazyMLguy/status/2137683877279985678"]
fetched_at: "2027-01-01T17:39:36Z"
---

# Basil-1B

## 出来ること

- 数学・コードを中心とする文章生成と推論を目的とした、1Bパラメータのブロック拡散言語モデル。公式モデルカードには Transformers を使う方法と、専用の basil-infer による単体・連続バッチ推論の例がある。評価値や生成速度は配布者の報告値。

## 目的・背景

- 作者らの論文は、計算資源を抑えた推論向け拡散言語モデルの構築を説明している。論文要旨によると、32トークン単位のブロック拡散、中間層を反復する構成、自己条件付けを採用し、学習レシピと推論高速化手法を提示している。

## 収録ファイル

- Hugging Faceのモデル配布ページにチェックポイントがあり、公式GitHubリポジトリには推論エンジンのほか、追加依存関係で利用する学習・ファインチューニング・強化学習関連コードが記載されている。

## 実行条件

- モデルカードの Transformers 例は trust_remote_code=True を指定する。専用推論エンジンは公式GitHub READMEの手順で uv sync を実行する。READMEでは BF16 は現代的な CUDA GPU、FP8 は Hopper または Blackwell（SM90以上）が条件とされている。記載された速度値はH200での評価条件に限られる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載の Transformers 例では AutoTokenizer.from_pretrained と AutoModelForCausalLM.from_pretrained で Rhine-AI/basil-1b を読み込み、trust_remote_code=True、torch_dtype=torch.bfloat16、device_map="auto" を指定して generate を呼び出す。専用エンジンの場合は公式READMEの Quickstart に従い、リポジトリを取得して uv sync 後、例として `uv run basil-infer --ckpt Rhine-AI/basil-1b --mode gated_of --precision fp8` を実行する。

## 変更履歴

- 2027-01-01: 初回登録

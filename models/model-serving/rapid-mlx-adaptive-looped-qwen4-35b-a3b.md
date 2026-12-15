---
name: "Adaptive-Looped-Qwen4-35B-A3B"
genre: "model-serving"
url: "https://huggingface.co/rapid-mlx/Adaptive-Looped-Qwen4-35B-A3B"
model: "rapid-mlx/Adaptive-Looped-Qwen4-35B-A3B"
license: "apache-2.0"
downloads: 0
likes: 48
created: "2026-12-09"
updated: "2026-12-13"
flags: ["unverified"]
risk_notes: "性能・メモリ使用量・互換性などの数値はモデルカード上の配布者の報告で、独立した再現確認は未確認。利用者側の環境での実用性も未確認。READMEに対応自然言語の明記がなく、日本語対応は不明。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rapidmlx/status/2131098294743150899"]
fetched_at: "2026-12-15T07:13:42Z"
---

# Adaptive-Looped-Qwen4-35B-A3B

## 出来ること

- 公式モデルカードは、Qwen4-35B-A3Bの中央16層を複数回通すtest-time latent depth scalingを説明している。Adaptive Fast Gearではトークンごとに1～3回のパスを選び、Max-Depth Gearでは3パスを実行すると記載。vLLM、SGLang、Transformers向けの利用例も掲載されている。ベンチマークの改善値は配布者の報告であり、独立実測ではない。

## 目的・背景

- 配布者は、固定ループ方式で生じるKVキャッシュ増加や性能低下を避け、推論時に深さを調整することを目的として説明している。カードによれば、基盤モデルの重みは変更せず、別途サイドカーを使う構成。これらの設計効果と比較結果は配布者の主張である。

## 収録ファイル

- モデルカードは、23.9 MBのサイドカーと、既存のQwen/Qwen4-35B-A3B-FP8基盤重みを使う構成を記載。NVIDIA向けのリポジトリとは別にApple Silicon向け4-bit MLX版へのリンクがある。ファイルの実体や各環境での動作はここでは検証していない。

## 実行条件

- モデルカード記載のNVIDIA向け手順はvLLM v0.34.0以降、または指定のSGLang構成を対象とし、基盤モデルQwen/Qwen4-35B-A3B-FP8とサイドカーを指定する。Transformersの例ではCUDAデバイスを指定している。必要メモリや依存関係の完全な組み合わせは環境により異なり、実機での条件確認は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにはTransformersで `pip install -U transformers accelerate` の後、`AutoModel.from_pretrained("rapid-mlx/Adaptive-Looped-Qwen4-35B-A3B", device_map="auto")` を呼ぶ例がある。またNVIDIA向けにはリポジトリをcloneして `pip install -e .` を行い、vLLMでは `VLLM_LOOPED_CKPT` と適応モード設定を環境変数で指定して `vllm serve Qwen/Qwen4-35B-A3B-FP8` を実行する手順を掲載。SGLang向けの起動例もある。コマンドはいずれも配布者の資料に記載された手順で、実行確認済みではない。

## 変更履歴

- 2026-12-15: 初回登録

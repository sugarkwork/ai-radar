---
name: "Adaptive-Harmonic-Inkling-2-Mini-4bit-MLX"
genre: "coding-agent"
url: "https://huggingface.co/rapid-mlx/Adaptive-Harmonic-Inkling-2-Mini-4bit-MLX"
model: "rapid-mlx/Adaptive-Harmonic-Inkling-2-Mini-4bit-MLX"
license: "apache-2.0"
downloads: 1301
likes: 15
created: "2026-12-11"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "投稿の「16 GB RAMで実行」は条件付き。モデルカードは24 GB以上のApple Silicon統合メモリを要求し、16 GB機ではSSDオフロードを使う場合も動作すると記載している。ベンチマーク値と性能比較は配布者の報告であり、独立検証は未確認。サイドカーはApache-2.0とされる一方、ベースモデルの重みは上流モデルのライセンスに従うため、ベース側の利用条件はこのページだけでは確定できない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rapidmlx/status/2132545767051231299"]
fetched_at: "2026-12-26T14:42:59.554124+00:00"
---

# Adaptive-Harmonic-Inkling-2-Mini-4bit-MLX

## 出来ること

- Apple Silicon上でMLX版モデルを使ったテキスト生成ができる。モデルカードにはmlx-lmでのロード例、対話実行、OpenAI互換ローカルサーバーの起動例がある。配布者は推論時に48層相当から84層相当へ深さを切り替える方式と、複数ベンチマークの結果を報告している。性能値は配布者の報告として扱う。

## 目的・背景

- モデルカードの説明では、ベース重みを変更せず4.04 MBのharmonic adapterを組み合わせ、推論時の計算深度を調整する構成。配布者は、推論が停滞するケースで深いモードへ移る狙いを説明している。

## 収録ファイル

- 配布ページの説明では、4-bit MLX形式のベース重みと、同梱された約4.04 MBのOrbit-2 harmonic adapterを収録。

## 実行条件

- Apple Silicon向けのMLXモデル。モデルカードのQuickstartは24 GB以上の統合メモリを要求し、16 GB機ではSSDオフロード利用時にも動作すると記載。mlx-lmまたはrapid-mlxを使う手順が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- mlx-lmを使う場合は、`pip install --upgrade mlx-lm`の後、`mlx_lm.load`でモデルID `rapid-mlx/Adaptive-Harmonic-Inkling-2-Mini-4bit-MLX` をロードし、`generate`でテキスト生成する。対話利用は `mlx_lm.chat --model "rapid-mlx/Adaptive-Harmonic-Inkling-2-Mini-4bit-MLX"`。配布元独自のrapid-mlx手順では `rapid-mlx chat adaptive-harmonic-inkling-2-mini-4bit --think` と `rapid-mlx serve adaptive-harmonic-inkling-2-mini-4bit` を案内している。

## 変更履歴

- 2026-12-26: 初回登録

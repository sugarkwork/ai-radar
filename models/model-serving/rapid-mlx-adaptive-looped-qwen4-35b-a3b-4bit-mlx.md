---
name: "Adaptive-Looped-Qwen4-35B-A3B-4bit-MLX"
genre: "model-serving"
url: "https://huggingface.co/rapid-mlx/Adaptive-Looped-Qwen4-35B-A3B-4bit-MLX"
model: "rapid-mlx/Adaptive-Looped-Qwen4-35B-A3B-4bit-MLX"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカード記載のベンチマーク、性能・メモリ値、動作条件は独立に検証していない。実用時の再現性は未確認。"
downloads: 974
likes: 11
created: "2026-12-09"
updated: "2026-12-13"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rapidmlx/status/2131098294743150899"]
fetched_at: "2026-12-15T07:13:43Z"
---

# Adaptive-Looped-Qwen4-35B-A3B-4bit-MLX

## 出来ること

- 配布者の説明では、Apple Silicon向け4-bit MLXモデルにループアダプターを組み合わせ、トークンごとに計算深度を調整する推論を提供する。モデルカードはAdaptive Fast Gear、最大深度の実行、ループなしの比較実行を案内している。性能向上やメモリ使用量の数値は配布者のベンチマーク報告であり、独立実測ではない。

## 目的・背景

- 配布者は、固定ループ方式のモデルで生じるKVキャッシュ増加や性能低下などを課題として挙げ、本モデルではベース重みを保持したまま適応的な深度調整を行うと説明している。これらの課題評価と効果は配布者の主張。

## 収録ファイル

- モデルカードによると、4-bit MLXのベース重みと約23.9 MBのループアダプターを含む。配布者はApache-2.0で公開したと記載している。

## 実行条件

- モデルカード記載の目安はApple Siliconの統合メモリ34.12 GB。rapid-mlx v1.1.7以降で短縮エイリアスを使えるとされる。最低要件や他の環境での動作は同カードでは確定できず、実際の動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の標準起動例は `rapid-mlx serve rapid-mlx/Adaptive-Looped-Qwen4-35B-A3B-4bit-MLX`。最大深度では `--no-loop-adaptive`、ループなしの比較では `--loop 1` を付ける。同カードはアダプターを既存のQwen4-35B-A3B-4bit-textキャッシュに適用する例も示している。コマンドは出典記載の手順で、実行確認はしていない。

## 変更履歴

- 2026-12-15: 初回登録

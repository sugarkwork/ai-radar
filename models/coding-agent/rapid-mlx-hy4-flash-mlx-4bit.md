---
name: "rapid-mlx/Hy4-flash-MLX-4bit"
genre: "coding-agent"
url: "https://huggingface.co/rapid-mlx/Hy4-flash-MLX-4bit"
model: "rapid-mlx/Hy4-flash-MLX-4bit"
license: "other"
flags: ["unverified"]
risk_notes: "ベンチマーク、メモリ使用量、速度は配布者が記載した測定結果であり、独立検証は未確認。ライセンスはTencent Hy License Version 1.0で、Model-as-a-Service事業にはTencentとの別途書面ライセンスが必要と記載されている。"
downloads: 213
likes: 0
created: "2026-11-22"
updated: "2026-11-28"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rapidmlx/status/2124916429409636685"]
fetched_at: "2026-12-27T15:36:03Z"
---

# rapid-mlx/Hy4-flash-MLX-4bit

## 出来ること

- Hy4 flashをMLX形式に量子化したテキスト生成モデル。カード記載の評価ではGPQA Diamond 80.8、MMLU-Pro 83.3、MBPP+ pass@1 93.1。これらは配布者による評価結果。

## 目的・背景

- TencentのHy4-flash-FP8を元に、Apple Silicon Macでの実行を想定して量子化した派生モデル。配布者は、EngramテーブルをSSDから必要に応じて読み込み、128 GB統合メモリのMacでの実行を対象としていると説明している。

## 収録ファイル

- カードによると、重みはMLX形式の2,747テンソル。vision encoder (ViT)、MLP projector、DFly2 drafterは含まれない。tokenizer、chat template、generation configは元モデルから変更していない。ディスク上のサイズは139 GBと記載。

## 実行条件

- 配布者の推奨条件はApple Silicon Mac、統合メモリ128 GB以上、空きSSD容量約160 GB、Rapid-MLX 1.1.1以降。128 GB機では同時リクエストを1件にし、メモリを多く使う他アプリを終了するよう案内。メモリ・性能の数値は配布者の測定値。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Rapid-MLXを導入後、`rapid-mlx serve rapid-mlx/Hy4-flash-MLX-4bit` で起動する方法がモデルカードに記載。MLX LMを使う例として `mlx_lm.chat --model "rapid-mlx/Hy4-flash-MLX-4bit"` と、`mlx_lm.server --model "rapid-mlx/Hy4-flash-MLX-4bit"` も掲載されている。

## 変更履歴

- 2026-12-27: 初回登録

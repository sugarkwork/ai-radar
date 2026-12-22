---
name: "iris-360 Dev"
genre: "video-gen"
url: "https://huggingface.co/speridlabs/iris-360"
model: "speridlabs/iris-360"
license: "other"
downloads: 0
likes: 32
created: "2026-12-18"
updated: "2026-12-21"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/toyxyz3/status/2135356529721434112"]
fetched_at: "2026-12-22T17:19:22Z"
---

# iris-360 Dev

## 出来ること

- 公式資料の説明では、プロンプト、最大4枚の写真（16 GB GPUでは最大3枚）、または両方から3200×1600の360度パノラマを生成する。`dev`、`fast`、`base` の3 variantがあり、プロンプト単独では enhancer が既定で有効。公式READMEに記載された評価値・速度は作者による評価結果で、独立検証ではない。

## 目的・背景

- 作者は、場所全体を単一の3K equirectangular画像にし、360度ビューアで表示するモデルとして説明している。写真とパノラマを同一系列のトークンとして処理し、左右の継ぎ目を閉じる設計も作者の説明による。

## 収録ファイル

- モデルカードでは共有のtext encoder、tokenizer、VAE、schedulerと、各variantの重みを案内。`dev`/`fast` は既定で8-bit重み（各9.2 GB）、全精度版は各18.2 GB。`base` は全精度版のみとされる。

## 実行条件

- 公式READMEの記載は Python 3.12、PyTorch 2.13、CUDA 13.0、NVIDIA driver 580以降。作者は8-bit重みで16 GB GPU、全精度で24 GB GPUを最小条件として示す。実行環境での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順: `git clone https://github.com/speridlabs/iris-360.git`、`cd iris-360`、`uv sync --no-dev`。CLI例は `uv run python -m iris360.sample --prompt "a quiet alpine lake at dawn, a wooden pier" --variant fast`。Python APIでは `from iris360 import Iris360Pipeline` の後、`Iris360Pipeline.from_pretrained("speridlabs/iris-360", variant="fast")` を呼び、pipelineにプロンプトや `images=[...]` を渡す。写真入力時はprompt enhancerが既定で無効。

## 変更履歴

- 2026-12-22: 初回登録

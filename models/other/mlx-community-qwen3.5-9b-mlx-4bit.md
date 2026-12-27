---
name: "Qwen3.5-9B-MLX-4bit"
genre: "other"
url: "https://huggingface.co/mlx-community/Qwen3.5-9B-MLX-4bit"
model: "mlx-community/Qwen3.5-9B-MLX-4bit"
license: "apache-2.0"
downloads: 40077
likes: 210
created: "2026-03-02"
updated: "2026-03-23"
flags: ["unverified"]
risk_notes: "投稿は16GBメモリのMacを推奨しているが、対象READMEは必要メモリや当該構成での動作を明記していない。READMEはより最適化された変換が存在する可能性にも言及している。実用性能・投稿用途での再現性は未確認。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:31:50.628085+00:00"
---

# Qwen3.5-9B-MLX-4bit

## 出来ること

- Qwen3.5-9Bを4bit量子化したApple Silicon向けMLX配布モデル。READMEに画像を入力して説明を生成するPython例とCLI例が掲載されている。投稿者は日常会話・文章作成向けとして紹介しているが、この用途と16GB Macでの適合は配布READMEでは確認できない。

## 目的・背景

- 投稿者は、家庭用のローカルAIモデル一覧の一つとして本モデルを紹介し、家用の創作・娯楽用途を想定している。配布READMEによれば、元モデルQwen/Qwen3.5-9Bをmlx-vlmで4bit量子化した変換版。

## 収録ファイル

- MLX SafeTensors形式。README記載のディスクサイズは約5.6 GB。

## 実行条件

- READMEはApple Silicon向けとし、M1/M2/M3/M4 Macで効率的に動作すると説明している。mlx-vlmがフレームワークとして記載されている。必要メモリ、OSの最低バージョン、依存パッケージの固定バージョンはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEのPython例では `from mlx_vlm import load, generate` を読み込み、`load("mlx-community/Qwen3.5-9B-MLX-4bit")` でモデルとprocessorを取得して、`generate(...)` にprompt、画像パス、max_tokensを渡す。CLI例は `mlx_vlm generate --model mlx-community/Qwen3.5-9B-MLX-4bit --prompt "Describe this image" --image path/to/image.jpg --max-tokens 200`。

## 変更履歴

- 2026-12-27: 初回登録

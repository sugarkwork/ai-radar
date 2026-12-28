---
name: "Qwen2.5-Coder-1.5B-Instruct"
genre: "coding-agent"
url: "https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct"
model: "Qwen/Qwen2.5-Coder-1.5B-Instruct"
license: "apache-2.0"
downloads: 164085
likes: 168
created: "2024-09-18"
updated: "2025-01-12"
flags: []
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2131077987386736915"]
fetched_at: "2026-12-28T02:28:29.681055+00:00"
---

# Qwen2.5-Coder-1.5B-Instruct

## 出来ること

- コード生成、コード推論、コード修正を目的とする指示調整済みの1.5Bモデル。Qwenのモデルカードは数学および一般的な能力も維持すると説明している。

## 目的・背景

- Qwen2.5-Coderシリーズの1.5Bモデル。モデルカードによると、実世界の用途やコードエージェントの基盤を意識して開発された。

## 収録ファイル

- Hugging Faceのモデルリポジトリにモデルとトークナイザー関連ファイルを収録。

## 実行条件

- モデルカードはTransformersの利用例を掲載し、Transformers 4.37.0未満では `qwen2` に関するKeyErrorが起きると記載。最新のTransformersを推奨している。必要な実行時メモリや特定ハードウェアの条件はここでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのTransformers例では `pipeline("text-generation", model="Qwen/Qwen2.5-Coder-1.5B-Instruct")` を使ってロードする。具体的な会話入力ではチャットテンプレートを使う例も掲載されている。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "Ling-3.2-air-GGUF"
genre: "model-serving"
url: "https://huggingface.co/bartowski/Ling-3.2-air-GGUF"
model: "bartowski/Ling-3.2-air-GGUF"
license: "mit"
downloads: 139828
likes: 26
created: "2026-11-23"
updated: "2026-11-23"
flags: ["unverified"]
risk_notes: "投稿の「64GiBあれば運用可能」は配布ページで確認できず、IQ3_XXSのファイルサイズ55.67GBだけではKVキャッシュ等を含む実行時の必要メモリは確定しない。投稿の「124B-A5.5B」と異なり、配布ページ記載の元チェックポイントのパラメータ数は128B。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ren_ai_coach/status/2127581620395811261"]
fetched_at: "2026-12-15T08:02:18Z"
---

# Ling-3.2-air-GGUF

## 出来ること

- Ling-3.2-airをGGUF形式で利用できる。配布ページはテキスト・画像入力（画像入力にはmmprojファイルが必要）とMTPによる投機的デコードを説明している。元モデルカードの用途説明として、ワークフロー自動化、専門文書の推論、定量データ分析などを紹介している。これらは配布ページ上の説明であり、独立した性能検証ではない。

## 目的・背景

- inclusionAIのLing-3.2-airを元に、bartowskiがllama.cpp b12600で作成したimatrix量子化GGUF配布物。配布ページの説明では、元チェックポイントは128Bパラメータ。投稿の「124B-A5.5B」と一致することは配布ページから確認できない。

## 収録ファイル

- 複数の量子化GGUFと、画像入力用のmmprojファイルを掲載。IQ3_XXSは55.67GBで、配布者は「Lower quality」「comparable to Q3 quants」と説明している。量子化ファイルにより必要な保存容量と品質の説明は異なる。

## 実行条件

- モデルカードではllama.cppでの実行を案内し、この量子化はllama.cpp b12600で作成したと記載。対象アーキテクチャが新たに対応された場合は同リリース以降が必要と説明している。IQ3_XXSを64GiB環境で実行できるか、また実行時に必要となるメモリ総量は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例は、macOS/Linuxで `curl -LsSf https://llama.app/install.sh | sh` の後、`llama serve -hf bartowski/Ling-3.2-air-GGUF:Q4_K_M` を実行する手順。Windows向けには `winget install llama.cpp` の後に同じserveコマンドを示す。IQ3_XXSを使う場合はモデル名の量子化指定を該当するファイルに合わせる。これは配布ページ掲載手順で、ここでは実行確認していない。

## 変更履歴

- 2026-12-15: 初回登録

---
name: "PrismML llama.cpp"
genre: "model-serving"
url: "https://github.com/PrismML-Eng/llama.cpp"
flags: ["unverified"]
risk_notes: "READMEによる説明。実機性能は未検証。約6%のサイズ差は作者の記述。旧モデルのQ2_0形式は現行ビルドで読み込めない場合がある。"
repo: "PrismML-Eng/llama.cpp"
stars: 1159
forks: 243
open_issues: 103
size_kb: 491145
language: "C++"
created: "2026-02-25"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134123286292480225"]
fetched_at: "2026-12-22T14:32:41.723111+00:00"
---

# PrismML llama.cpp

## 出来ること

- Bonsaiの三値モデルを含むLLM推論をローカルで実行し、OpenAI互換APIサーバーを起動できる。READMEはPQ2_0形式をMetal、CUDA、HIP、CPU向けに推奨している。

## 目的・背景

- PrismMLがllama.cppをフォークし、低ビット形式と実行時機能を追加したもの。group-64形式はmainlineでも動作するとREADMEに記載されている。

## 依存関係

- C/C++実装でggmlを基盤とする。GPU利用時は選択したバックエンドに対応する環境が必要。stock llama.cppと本フォークのggmlライブラリは混用しない。

## 実行条件

- READMEはprism系統を案内し、prism-v6からのビルドを避けるよう指定している。旧形式を使う場合はprism-v5が必要。形式選択に迷う場合はgroup-64を推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは初回利用にBonsai-demoを推奨している。手動利用では対象形式のGGUFと対応ビルドを選ぶ。READMEのCLI例は `llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF`、サーバー例は `llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF`。これらはBonsai専用の例ではない。

## 変更履歴

- 2026-12-22: 初回登録

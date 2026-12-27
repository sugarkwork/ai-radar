---
name: "AtomicChat MiniCPM5-15B-A2.5B Uncensored GGUF"
genre: "other"
url: "https://huggingface.co/AtomicChat/MiniCPM5-15B-A2.5B-Uncensored-GGUF"
model: "AtomicChat/MiniCPM5-15B-A2.5B-Uncensored-GGUF"
license: "apache-2.0"
downloads: 81712
likes: 38
created: "2026-12-03"
updated: "2026-12-03"
flags: ["unverified"]
risk_notes: "配布者のページで確認できる評価では、許可された456件に対しAD-Q5_K_Mで22件、AD-Q4_K_M imatrixで24件の拒否が報告されている。「100回のテストで硬拒否ゼロ」は配布ページの記載と一致しない。評価値は配布者の報告で、独立実測ではない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/HeLi8866/status/2131902870333395167"]
fetched_at: "2026-12-27T06:38:41Z"
---

# AtomicChat MiniCPM5-15B-A2.5B Uncensored GGUF

## 出来ること

- MiniCPM5を改変してGGUFに変換したモデルをローカル推論に利用できる。配布ページにはllama.cpp、Ollamaなどでの起動例が掲載されている。

## 目的・背景

- 配布者は、許可された依頼、数学・科学問題で改変版を評価したと説明している。配布者の報告では、許可された456件に対してAD-Q5_K_Mは405件正答、22件拒否、18件誤答、11件が出力上限で途中終了。AD-Q4_K_M imatrixは24件拒否。投稿の「100回で硬拒否ゼロ」は配布ページの評価記載から確認できない。

## 収録ファイル

- 配布ページ記載の量子化版はIQ3_XXS（5.873 GB）、AD-Q4_K_M imatrix（9.301 GB）、AD-Q5_K_M（10.775 GB）、Q6_K（12.340 GB）、Q8_0（15.972 GB）。容量は配布者の記載。KVキャッシュ、実行時バッファ、OS用の追加メモリが必要とされている。

## 実行条件

- 配布ページはMiniCPM5 MoE対応のllama.cppを使用するよう案内している。モデル取得後、llama-serverにモデルパス、ホスト、ポート、コンテキスト長などを指定する起動例がある。必要な実メモリ量や特定ハードウェアでの動作は確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では、`hf download AtomicChat/MiniCPM5-15B-A2.5B-Uncensored-GGUF MiniCPM5-15B-A2.5B-Uncensored-AD-Q4_K_M.gguf --local-dir ./weights` で取得し、`llama-server -m ./weights/MiniCPM5-15B-A2.5B-Uncensored-AD-Q4_K_M.gguf --host 127.0.0.1 --port 8080 --jinja -c 2048 --parallel 1 -ngl 99` で起動する。

## 変更履歴

- 2026-12-27: 初回登録

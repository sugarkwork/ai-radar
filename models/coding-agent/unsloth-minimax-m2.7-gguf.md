---
name: "MiniMax-M2.7-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/unsloth/MiniMax-M2.7-GGUF"
model: "unsloth/MiniMax-M2.7-GGUF"
license: "other"
downloads: 13026
likes: 224
created: "2026-04-11"
updated: "2026-04-14"
flags: ["unverified"]
risk_notes: "モデルカードはライセンスをmodified-mitと表示する一方、提供されたAPIメタデータではlicense=other。LICENSEの条件を照合できず、利用条件は確定できない。Coding Agent能力やベンチマークは提供元の報告で、量子化版の独立評価ではない。投稿にある8K運用は未確認。"
type: "model"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ren_ai_coach/status/2132962692574982226"]
fetched_at: "2026-12-16T18:43:02Z"
---

# MiniMax-M2.7-GGUF

## 出来ること

- MiniMax-M2.7をGGUF形式で量子化したモデル。配布ページにはモデル規模229Bパラメータと記載。モデル提供元はMiniMax-M2.7のCoding Agent能力やベンチマーク結果を説明しているが、これらは提供元の報告であり、この量子化版での独立した性能確認ではない。

## 目的・背景

- 投稿者はVRAM 128GB向けのローカルLLM候補として紹介し、UD-IQ4_XSの重みサイズを108GB、8K運用を推算としている。

## 収録ファイル

- 配布ページにはUD-IQ1_MからUD-Q8_K_XL、BF16など複数のGGUF量子化ファイルが列挙されている。UD-IQ4_XSは108GB。

## 実行条件

- 配布ページはllama.cppでの利用手順を掲載し、macOS/Linux、Windows、ソースからのビルド、Dockerの例を示す。READMEにはGGUF実行時にCUDA 13.2を使わないよう注意書きがある。必要なVRAMや投稿にある8Kコンテキストでの実行可否は確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では、llama.cppを用意して `llama serve -hf unsloth/MiniMax-M2.7-GGUF:UD-Q4_K_M` でサーバーを起動するか、`llama cli -hf unsloth/MiniMax-M2.7-GGUF:UD-Q4_K_M` でCLIから実行する。コマンドは配布ページ記載の例であり、実行確認はしていない。

## 変更履歴

- 2026-12-16: 初回登録

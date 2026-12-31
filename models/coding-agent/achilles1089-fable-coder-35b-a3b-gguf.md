---
name: "fable-coder-35B-A3B-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/Achilles1089/fable-coder-35B-A3B-GGUF"
model: "Achilles1089/fable-coder-35B-A3B-GGUF"
license: "apache-2.0"
downloads: 1754
likes: 5
created: "2026-07-14"
updated: "2026-07-27"
flags: ["unverified"]
risk_notes: "配布者のメモリ適合目安は実機での独立検証値ではない。前回案にあった8K時のメモリ推算は、この配布ページでは確認できないため記載していない。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ren_ai_coach/status/2138438306761253052"]
fetched_at: "2026-12-31T21:02:45Z"
---

# fable-coder-35B-A3B-GGUF

## 出来ること

- 配布ページは、fable-coder-35B-A3BのGGUF量子化版を提供している。配布者は35B MoE（約3B active）のエージェント型コーディングモデルと説明し、Q8_0、Q6_K、Q5_K_M、Q4_K_Mを掲載している。llama.cppでの起動例のほか、Pi、vLLM、Ollamaなどから利用する手順も掲載されている。

## 目的・背景

- 配布者の説明によると、各量子化は単一ファイルとして配布され、必要な量子化だけ取得できる。GGUFはbf16 masterからllama.cppのllama-quantizeで量子化したとしている。MTPブロックを含むため、古いllama.cppでは読み込みに失敗する場合があるとして互換性情報も掲載している。

## 収録ファイル

- Q4_K_M（21.7 GB）、Q5_K_M（25.3 GB）、Q6_K（29.2 GB）、Q8_0（37.8 GB）のGGUFファイルが掲載されている。配布者の適合目安は、Q4_K_Mが24GB、Q5_K_Mが32GB、Q6_Kが32～48GB、Q8_0が48GB以上のGPUまたは64GB Mac。目安は配布者の記載であり、独立した実機検証値ではない。

## 実行条件

- 配布者はMTPブロックを保持したGGUFの利用には比較的新しいllama.cppが必要と説明している。掲載された実行例はQ6_Kファイル、コンテキスト長32768、GPUレイヤー指定99。古いビルドでblk.40のテンソル読み込みに失敗する場合はllama.cppの更新を案内している。blk.40を除去する掲載スクリプトを使う場合はPythonのggufパッケージが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では、`llama-server -m fable-coder-35B-A3B-Q6_K.gguf -c 32768 -ngl 99` で起動する。Hugging Face CLIでは対象リポジトリと取得するGGUFファイル名を指定してダウンロードできる。Pi、vLLM、Ollamaなどの設定例も掲載されている。古い実行環境向けにはggufパッケージを使いblk.40を除去するPythonコード例がある。配布者はこれを投機的デコード用ヘッドの除去と説明している。

## 変更履歴

- 2026-12-31: 初回登録

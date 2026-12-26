---
name: "Loyal Puli 1.5 30B GGUF"
genre: "model-serving"
url: "https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B-GGUF"
model: "LoyalAI/Loyal-Puli-1.5-30B-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "速度・一致率などの数値は配布者が記載した測定結果で、独立検証は確認できていません。TQ1_Gは同梱パッチ適用済みのllama.cppが必要です。No Anthropic License v1.0にはAnthropic製品での利用・出力利用および学習等に関する制限があります。"
downloads: 13039
likes: 16
created: "2026-12-24"
updated: "2026-12-24"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/aiaicreate/status/2136636894297694271"]
fetched_at: "2026-12-26T10:21:09+00:00"
---

# Loyal Puli 1.5 30B GGUF

## 出来ること

- MetaのMuse Glimmer 1.5 30Bを基にしたLoyal Puli 1.5のGGUF配布物。配布ページでは、推論とツール呼び出しに対応すると説明されています。llama.cppではOpenAI互換APIサーバーまたはCLIから利用できます。

## 目的・背景

- 配布者の説明によると、TQ1_G版はPuli 1.5のpacked ternary形式を保持する版で、通常のGGUF量子化版は一般的なllama.cppで実行できる形式です。ページには各版のサイズと、16-bit GGUFを基準にした比較結果が掲載されています。

## 収録ファイル

- TQ1_G（7.6 GB）、Q8_0（29.6 GB）、Q6_K（22.9 GB）、Q5_K_M（19.8 GB）、Q4_K_M（16.9 GB）と、TQ1_G用の`llama.cpp-puli-tq1g.patch`。配布ページ記載のモデル規模は28B parametersです。

## 実行条件

- 通常版はMuse Glimmer対応を含むllama.cppが必要で、配布者はbuild 13449でテストしたと記載しています。TQ1_G版はllama.cppのb13449に同梱パッチを適用してビルドする必要があります。配布者によるとTQ1_GパッチはCPUとApple Metal向けカーネルを追加します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 通常版の例：`llama-server -hf LoyalAI/Loyal-Puli-1.5-30B-GGUF:Q4_K_M --jinja -c 32768`で起動し、`http://127.0.0.1:8080/v1`のOpenAI互換APIを呼び出します。TQ1_G版はllama.cppのb13449を取得し、配布ページ掲載のパッチを適用してビルド後、`build/bin/llama-server -hf LoyalAI/Loyal-Puli-1.5-30B-GGUF:TQ1_G --jinja -c 32768`で起動します。

## 変更履歴

- 2026-12-26: 初回登録

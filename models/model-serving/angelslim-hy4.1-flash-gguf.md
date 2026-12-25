---
name: "Hy4.1-flash-GGUF"
genre: "model-serving"
url: "https://huggingface.co/AngelSlim/Hy4.1-flash-GGUF"
model: "AngelSlim/Hy4.1-flash-GGUF"
license: "Tencent Hy License, Version 1.0"
flags: ["unverified"]
risk_notes: "READMEにはSPARK-4Bit-Fastの説明があるが、確認時のファイル一覧では該当ファイルを確認できない。逆に一覧にはREADME未記載のIQ2_CHがある。後半の実行例には旧Hy4-flashのファイル名が残っている。各実行環境の互換性と必要メモリの厳密な下限は不明。"
downloads: 8
likes: 22
created: "2026-12-24"
updated: "2026-12-24"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/TencentAI_News/status/2136040897888637336"]
fetched_at: "2026-12-25T08:24:19Z"
---

# Hy4.1-flash-GGUF

## 出来ること

- TencentのHy4.1-flashをGGUF形式でローカル推論に利用するための量子化重み。元モデルはテキストと画像を入力し、テキストを生成するMoEモデル。画像入力には対応ランタイムと対応する画像プロジェクターが必要。配布元はllama.cppなどの利用例を掲載している。

## 目的・背景

- 大規模なMoEモデルを量子化し、用途やストレージ容量に応じて重みを選択できるようにする配布。配布元はMacやNVIDIA環境での速度測定も掲載しているが、測定条件はランタイムごとに異なる。速度は配布元の報告値。

## 収録ファイル

- ファイル一覧にはQ4_K_M、Q3_K、IQ2_AH、IQ2_CHの各2分割GGUFとSPARK-4Bitの単一GGUF、README、LICENSEがある。分割版は両方のファイルを同じディレクトリに置く。READMEのサイズ表と実際の一覧には一部差異がある。

## 実行条件

- READMEはllama.cppの利用手順をmacOS、Linux、Windows向けに掲載。手動実行ではHy4.1のアーキテクチャと対象の量子化形式に対応するビルドが必要。重みだけでも大容量であり、実行時にはコンテキスト等の追加メモリも考慮する。LICENSEはTencent Hy License 1.0。MaaSの大規模事業には第10条の別ライセンス条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEのllama.cpp例では、対応版を用意して `llama cli -hf AngelSlim/Hy4.1-flash-GGUF:Q4_K_M` で対話、`llama serve -hf AngelSlim/Hy4.1-flash-GGUF:Q4_K_M` でサーバー起動。Windows向けには `winget install llama.cpp` を案内している。手動指定時は配布先のHy4.1形式の実ファイル名を使う。

## 変更履歴

- 2026-12-25: 初回登録

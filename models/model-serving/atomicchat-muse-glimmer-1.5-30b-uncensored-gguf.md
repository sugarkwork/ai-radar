---
name: "Muse Glimmer 1.5 30B Uncensored GGUF (AtomicChat)"
genre: "model-serving"
url: "https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF"
model: "AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF"
license: "apache-2.0"
downloads: 58407
likes: 323
created: "2026-12-18"
updated: "2026-12-19"
flags: ["unverified"]
risk_notes: "拒否挙動・評価値は配布者AtomicChatの報告で、独立検証ではない。評価条件は同カード記載のプロンプト集合・llama.cpp設定等に限られる。カードにはWindows/macOS/Linuxの起動例があるが、実行環境ごとの動作は未確認。"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/xiangxiang103/status/2134266024900051016"]
fetched_at: "2026-12-20T03:17:19.171785+00:00"
---

# Muse Glimmer 1.5 30B Uncensored GGUF (AtomicChat)

## 出来ること

- MetaのMuse Glimmer 1.5をベースとする画像・テキスト対応GGUFモデル。AtomicChatは拒否方向の編集を加えた実験的派生版と説明し、標準GGUF用のrank-1 LoRAも掲載している。編集後の拒否挙動やベンチマーク値は配布者の自己報告であり、独立実測として扱わない。

## 目的・背景

- 配布者の説明では、英語の有害・無害プロンプトから得た拒否方向をモデルの書き込み箇所に適用し、元モデルが拒否する一部の依頼にも回答する派生版。安全制約を弱める目的と限界の評価は利用者が判断する。

## 収録ファイル

- 複数のGGUF量子化版を掲載。配布者はQ4_K_M（16.94 GB）をサイズと精度のバランスを取る開始候補として挙げ、CUDAで画像を使う場合はBF16 vision projector（3.85 GB）を追加する手順を記載。標準GGUF向けrank-1 LoRAも掲載されている。

## 実行条件

- モデルカードはllama.cppのQ4_K_M起動例を掲載し、macOS/Linux向けインストール、WindowsのWinGet、ソースビルド、Dockerの手順も示す。カード上の評価測定はllama.cpp af0cdb0a1e50、H100 PCIe 80 GB等の条件。利用者の実機での動作、必要メモリはコンテキスト長やキャッシュ等に依存し、ここでは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の基本例：llama.cppを用意し、`llama-server -m Muse-Glimmer-1.5-30B-Uncensored-Q4_K_M.gguf --jinja -ngl 99 -c 8192 -np 1 -fa on` を実行する。カードには配布リポジトリ指定で取得・起動する `llama serve -hf AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF:Q4_K_M` の例もある。画像入力には別途vision projectorとmmproj関連フラグを指定する。

## 変更履歴

- 2026-12-20: 初回登録

---
name: "Understanding the Principles and Techniques of Efficient LLM Inference"
genre: "article"
url: "https://arxiv.org/abs/2612.51084"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "iPhone 15 Proの数値は論文がZhang・Huang (2025) の既報として引用したもの。論文本文はF16でCPU 2スレッド17.0 tok/s、GPU有効12.8 tok/s、Q4で29.6対33.5 tok/sと記載し、F16の測定条件をice-cooledと説明する。投稿だけでは冷却条件やQ4形式などの詳細が分からず、この候補論文も独立した再測定ではない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/crazyMLguy/status/2139199678621335558"]
fetched_at: "2027-01-02T13:11:21.529455+00:00"
---

# Understanding the Principles and Techniques of Efficient LLM Inference

## テーマ

- LLM推論でCPU・GPUの処理性能が、処理段階や重みの数値精度によってどう変わるかを整理し、プロセッサ選択や切り替えの条件を分析する論文。

## 著者の主張

- 論文は、iPhone 15 Pro上のLlama-3.2-1Bについて、CPU 2スレッドとGPU有効構成の生成速度を比較している。記載値はF16でCPU 17.0、GPU 12.8 tok/s、Q4でCPU 29.6、GPU 33.5 tok/s。論文ではこの測定を既報研究の結果として引用し、精度によって有利なプロセッサが変わる例として扱う。

## 裏取り・注意点

- arXiv本文でモデル、端末、CPUスレッド数、精度、速度を確認。F16の比較について本文は「ice-cooled iPhone 15 Pro」と記載している。数値は論文が引用する既報の測定であり、本候補論文による独立実測ではない。投稿にない冷却条件やQ4形式などの詳細は、この候補の本文だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [候補論文（arXiv）](https://arxiv.org/abs/2612.51084) のTable 2および§7.1。論文が引用する元研究：[Challenging GPU Dominance: When CPUs Outperform for On-Device LLM Inference](https://arxiv.org/abs/2505.06461)。

## 変更履歴

- 2027-01-02: 初回登録

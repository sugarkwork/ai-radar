---
name: "Memory Efficient Audio Synthesis with Decoupled Temporal Depth Diffusion Transformers"
genre: "tts-audio"
url: "https://arxiv.org/abs/2607.23811"
published: "2026-11-02"
flags: ["unverified"]
risk_notes: "性能値は論文著者らの報告で、独立した実測ではありません。デバイス実装の対象ハードウェアについて、arXivの要旨にはAMXとする記載がある一方、本文ではSMEと記載されています。論文は出荷版が研究用構成と異なるとも述べています。対象ハードウェアや実装条件の詳細は確定できません。"
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/_bobertdowney/status/2120989026174001623"]
fetched_at: "2026-12-21T01:34:22.419985+00:00"
---

# Memory Efficient Audio Synthesis with Decoupled Temporal Depth Diffusion Transformers

## テーマ

- Apple所属の著者らが、意味音声トークンをResidual Vector Quantization（RVQ）の音声表現へ変換するデトークナイザーを提案する研究論文。ストリーミングエンコーダー、時間方向のデコーダー、RVQの深さ方向で共有するデコーダーから構成し、時間処理と深さ処理を分離する。

## 著者の主張

- 著者らによると、DiT形式の段階条件付けを使う単一の共有デコーダーと固定長KVキャッシュを採用し、系列長に依存しない実行時メモリーを目指す。Siri Expressive Voices向けのオンデバイス実装について、生成ステップあたり約10 ms、実時間の約16倍、ピーク実行時メモリー約21 MB、オンデバイス資産329 MBと報告している。これらは論文著者らの記載値である。

## 裏取り・注意点

- arXiv掲載の論文本文では、研究構成と出荷時の本番構成は異なり、本番版は圧縮・最適化されて複数のハイパーパラメーターも異なると説明されている。要旨の一箇所はAMXを記載する一方、同じ要旨の別箇所と本文はSMEを記載しており、ハードウェア表記に食い違いがある。公開された利用手順や配布モデルは確認できず、この論文の記載だけから第三者が同じ音声合成を実行できるとは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載の論文（v3）。著者：Dongseong Hwang、Prasanth Yadla、Kaan Elgin、Shifas Padinjaru Veettil、Sivanand Achanta、Dipjyoti Paul、Ramya Rasipuram、Tyler Johnson、Emad Soroush、Chung-Cheng Chiu、Zhifeng Chen。

## 変更履歴

- 2026-12-21: 初回登録

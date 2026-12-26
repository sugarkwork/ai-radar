---
name: "Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models"
genre: "article"
url: "https://arxiv.org/abs/2612.41143"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "記載した性能値・効果は論文著者による実験報告であり、独立した再現確認ではない。結果は論文記載のモデル、設定、ハードウェア、ワークロードに依存する。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2136616733108547890"]
fetched_at: "2026-12-26T15:27:01.119781+00:00"
---

# Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models

## テーマ

- ループ型Transformerで各passがKVを読み書きする際、参照するKVの選択が後続passのhidden stateや保存されるKVにも影響する問題を分析。論文は、readerの性能と、そのreaderが作るprefixの品質が一致しない場合があると報告している。

## 著者の主張

- 著者らは、KVの読み取り依存関係を追跡してprefillのクリティカルパスや共有可能なprefixを分析し、vLLMでのprefix共有方式と、深さをまたいでprefixを再利用するread-only terminal reuse（RTR-RO）を検討したと述べる。論文要旨では、RTR-ROについて12-pass時にprefillが2.97倍速く、メモリが72 GiBから24 GiBになったと報告している。

## 裏取り・注意点

- arXivの論文本文で、実験にOuroおよびARLoopを使い、推論系の実験ではvLLM等を用いたことを確認した。要旨の2.97倍・72→24 GiBも本文と一致する。これらは論文著者が示した実験結果であり、独立実測や一般のモデル・環境での再現を確認したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび本文: https://arxiv.org/abs/2612.41143

## 変更履歴

- 2026-12-26: 初回登録

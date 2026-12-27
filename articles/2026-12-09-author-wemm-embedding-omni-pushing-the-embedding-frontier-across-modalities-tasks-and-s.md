---
name: "WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales"
genre: "article"
url: "https://arxiv.org/abs/2612.15097"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "性能や実サービスでの効果は論文著者による報告で、独立した再現・実測は確認していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131269259313471869"]
fetched_at: "2026-12-27T21:07:11.810406+00:00"
---

# WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales

## テーマ

- WeMM-Embedding-Omniのマルチモーダル埋め込みモデル群と学習・評価を扱う技術報告。テキスト、画像、視覚文書、音声、音声付き動画、および混在入力を対象としている。

## 著者の主張

- 著者は、0.9Bから35B-A3Bまでのモデルを3段階で学習し、公開ベンチマークで既存手法を上回ったと報告している。35B-A3BはMMEB-v3で65.4、MAEBおよびMVEBでは既存ベースラインより約10ポイント高いとしている。また、WeChatの実タスクで強いベースラインを上回る効果があったと述べている。これらは論文著者の報告であり、独立評価として確認された結果ではない。

## 裏取り・注意点

- arXivの一次ページで論文タイトル、要旨、公開日を確認。要旨は対応モダリティ、3段階の学習、評価に関する著者の主張、およびコードと重みを公開した旨を記載している。公式GitHub READMEも確認し、Omniのモデルサイズとベンチマーク値を掲載している。論文は技術報告として採用する。性能・実サービス効果の独立再現や実機検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文ページ](https://arxiv.org/abs/2612.15097) · [Tencent公式GitHub README](https://github.com/Tencent/WeMM-Embedding/blob/main/README.md)

## 変更履歴

- 2026-12-27: 初回登録

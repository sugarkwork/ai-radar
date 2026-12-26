---
name: "SADL: On the Demand-Supply Geometry of Representation Collapse"
genre: "article"
url: "https://arxiv.org/abs/2611.21596"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "崩壊率、effective rank、予測誤差、制御成功率は論文著者らが記載した実験結果であり、この確認では独立再現していない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NFT_Chen/status/2132808982326833384"]
fetched_at: "2026-12-26T09:53:12.727137+00:00"
---

# SADL: On the Demand-Supply Geometry of Representation Collapse

## テーマ

- JEPAではprojector出力が正則化されていてもencoderの表現崩壊を防げない場合があるとして、表現差の「需要」とencoderが保持してprojectorへ渡せる「供給」の不一致を扱う。

## 著者の主張

- 著者らは、異なる入力に共通する成分がencoder表現を支配し、BatchNorm projectorがその成分を除くため、projector後段の正則化ではencoderの表現差を保てず縮退すると説明する。提案手法SADLは、projectorが要求する表現差に対してencoder側の供給が不足した場合にencoderへ制約を加える。論文では補助ネットワーク、追加の学習パラメータ、アーキテクチャ変更を導入しないと述べ、複数のDemand Regularizerとの利用を報告している。

## 裏取り・注意点

- arXiv掲載の論文ページでタイトル、著者、要旨、初回投稿日を確認。要旨に記載された実験値は著者らの報告として扱い、独立した実機検証や再現結果とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ（要旨・投稿履歴）: https://arxiv.org/abs/2611.21596

## 変更履歴

- 2026-12-26: 初回登録

---
name: "Introducing Neo-Flash-Base & Neo-Lite-Base"
genre: "article"
url: "https://www.arcee.ai/blog/introducing-neo-flash-base-and-neo-lite-base"
published: "2027-01-01"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/arcee_ai/status/2139048862539010536"]
fetched_at: "2027-01-01T23:21:54.063884+00:00"
---

# Introducing Neo-Flash-Base & Neo-Lite-Base

## テーマ

- Neo-Lite-BaseとNeo-Flash-Baseの学習・モデル設計および、ArceeがNeo向けに改良した学習パイプライン。記事では、学習データ生成、レイヤールーピング、長文脈学習、低精度MoE学習、学習障害からの復旧について解説している。

## 著者の主張

- Arcee AI Teamは、Neo-Liteで原文の主張と依存関係を記録するclaim ledgerを使い、文書を複数の文体で言い換え、生成文の忠実性を監査する手順を説明している。コードデータでは、リポジトリのコードを複数の順序でパッキングし、元コードに基づくドキュメント、チュートリアル、Q&A、単体テスト案などを合成したという。モデル学習では中間24層を3回通すレイヤールーピング、MXFP8およびNVFP4のMoEメガカーネル、64Kから512Kへのコンテキスト拡張を記述。さらに、学習時のハードウェア・ソフトウェア障害を修復・エスカレーションするAstromechについて、著者らの運用報告を掲載している。これらは記事の著者による説明・報告であり、独立実測としては扱わない。

## 裏取り・注意点

- 公式記事本文に上記の技術説明と公開日（2027-01-01）が記載されている。記事自体が手順・設計説明の一次資料となる。学習性能、効率、障害復旧率などの数値や効果はArceeによる報告であり、この登録では独立再現・実機検証を行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Arcee AI Team, “Introducing Neo-Flash-Base & Neo-Lite-Base” — https://www.arcee.ai/blog/introducing-neo-flash-base-and-neo-lite-base

## 変更履歴

- 2027-01-02: 初回登録

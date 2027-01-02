---
name: "ModernELECTRA: Replaced-Token Detection with Boundary-Window Reconstruction for Compact Encoders that Classify and Embed"
genre: "article"
url: "https://arxiv.org/abs/2611.31495"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "ベンチマーク値とFlashDeBERTaの速度・メモリ比較は論文著者の報告であり、この確認では独立再現していません。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/kalyan_kpl/status/2126610875218006128"]
fetched_at: "2027-01-02T09:50:29.621948+00:00"
---

# ModernELECTRA: Replaced-Token Detection with Boundary-Window Reconstruction for Compact Encoders that Classify and Embed

## テーマ

- ELECTRA型の置換トークン検出（RTD）に境界ウィンドウ再構成（BWR）を加える、分類と埋め込み向けコンパクトエンコーダの事前学習手法。

## 著者の主張

- 論文は、各トークンを含む3〜12トークンの窓をサンプリングし、識別器の最終層にある窓両端の隠れ状態だけから対象トークンの元の識別子を再構成するBWRを説明しています。RTDに加え、事前学習済み生成器の固定、hard negative向け温度カリキュラム、512から8192トークンへの系列長カリキュラムを組み合わせ、英語モデルEdgeCoder-31Mと46言語対応とするEdgeCoder-Multilingual-61Mを学習したとしています。著者報告のGLUEスコアはそれぞれ86.0、85.1です。またFlashDeBERTaについて、4096トークン時に参照実装比で10倍高速、メモリ93%削減と記載しています。これらの性能値は論文中の著者報告です。

## 裏取り・注意点

- arXivの書誌情報でタイトル、著者、投稿日を確認し、論文要旨でBWRの構成、モデル規模・対象言語数、GLUE値およびFlashDeBERTaの比較値を確認しました。各性能値の独立再現や実用環境での動作は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ（要旨・投稿履歴）: https://arxiv.org/abs/2611.31495

## 変更履歴

- 2027-01-02: 初回登録

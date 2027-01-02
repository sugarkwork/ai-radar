---
name: "〖MOSS-Image〗映画ポスターから漫画1ページまで！日本語で5種のデザインを作ってみた（プロンプト付き）"
genre: "article"
url: "https://note.com/sepiablue/n/nd3096aaa7f25"
published: "2026-10-24"
flags: ["unverified"]
risk_notes: "記事に掲載された5作例の著者報告であり、独立した再現・性能評価ではない。著者は小説表紙で濁点が抜けた例、漫画で指定外の文字が加わった例も報告している。環境によって同一画像にならない可能性は記事内でも示されている。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/sep_is_heim/status/2126511900246819043"]
fetched_at: "2027-01-02T08:02:41.016901+00:00"
---

# 〖MOSS-Image〗映画ポスターから漫画1ページまで！日本語で5種のデザインを作ってみた（プロンプト付き）

## テーマ

- MOSS-Image Baseを使い、日本語の文字を含む映画ポスター、女性誌表紙、CDジャケット、小説表紙、漫画1ページの5種類をComfyUIで生成する設定とプロンプトを紹介する記事。

## 著者の主張

- 著者は、共通設定としてMOSS-Image Base、Qwen 3.5 9Bテキストエンコーダー、Flux2 VAE、Euler／sgm_uniform、50 steps、CFG 3、seed 20261020、SkipLayerGuidanceDiTSimpleのsingle_layers 22、1024×1536（CDジャケットのみ1280×1280）を記載。文字ごとにtext・caption・bboxを置くJSONレイアウトを説明し、各作例のプロンプトを掲載している。著者の作例では文字が概ね指定どおり描かれたと報告する一方、小説表紙の「めぐる」が「めくる」になり、漫画には指定外の文字が加わったとしている。

## 裏取り・注意点

- 公式MOSS-Image BaseユーザーガイドはJSONレイアウト入力、bboxのyxyx順と中央原点座標、50以上の推奨ステップ、Euler推奨、文字描画の不確実性を説明しており、記事の形式・設定の根拠と整合する。日本語について公式ガイドは「Chinese and other languages are also supported」とするが、日本語を個別に明記していないため、日本語対応の公式な明示根拠とはならない。画像の品質や文字精度に関する結果は記事著者の報告で、独立検証は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日・設定・プロンプト・著者の作例報告）：https://note.com/sepiablue/n/nd3096aaa7f25
公式MOSS-Image Base User Guide（推奨設定・JSONレイアウト仕様・文字描画上の注意）：https://github.com/OpenMOSS/MOSS-Image/blob/main/USERGUIDE.md

## 変更履歴

- 2027-01-02: 初回登録

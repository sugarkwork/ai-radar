---
name: "骨組みから、映像が生まれる夜 ― 12月27日 夜版 ローカルAIニュース｜PixRenderer・EverWorld Omni・MeRiTA"
genre: "article"
url: "https://note.com/ashibi_note/n/n1fbb8957a3d6"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "記載された機能・VRAM目安・性能比較は記事および研究チームの公開資料に基づく。この記事や独立した実機検証による再現性・実用性の確認はない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137159727448572293"]
fetched_at: "2026-12-28T07:14:37.875942+00:00"
---

# 骨組みから、映像が生まれる夜 ― 12月27日 夜版 ローカルAIニュース｜PixRenderer・EverWorld Omni・MeRiTA

## テーマ

- PixRenderer、EverWorld Omni、ComfyUI-MeRiTAのローカル実行を扱う技術紹介記事。PixRendererでは、グレーボックス、深度、線画、点群、骨格などの構造動画に、プロンプトと任意の参照画像を組み合わせて映像を生成する方法を紹介している。

## 著者の主張

- 著者はPixRendererについて、推論時にVAEを外した構成によりVRAM使用量を抑え、構造を保ちながら見た目を加えられると説明している。ストリーミング版は24GB級GPU、オフライン版は32GB級が目安とし、論文にある25.65fpsは2枚のGPUと未公開の高速エンジンによるため公開版では再現できないと注意している。

## 裏取り・注意点

- PixRendererの公式READMEは、構造動画・プロンプト・任意の画像を入力にできること、Wan2.2-TI2V-5Bを基盤とすること、推論時にVAEを使わず12フレーム単位・4ステップで描画することを記載している。READMEはストリーミング版の24GB GPU目安と、論文の25.65fpsに使われた2 GPU・8-bit構成が公開リリースに含まれないことも明記している。論文の性能値は研究チームの報告であり、記事やこの確認で独立実測した値ではない。記事に記された使い勝手や用途の実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://note.com/ashibi_note/n/n1fbb8957a3d6
PixRenderer公式README: https://github.com/Enderfga/PixRenderer
PixRenderer論文: https://arxiv.org/abs/2612.41443

## 変更履歴

- 2026-12-28: 初回登録

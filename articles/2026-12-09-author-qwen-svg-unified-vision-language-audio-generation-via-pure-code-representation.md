---
name: "Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation"
genre: "article"
url: "https://arxiv.org/abs/2612.15631"
published: "2026-12-09"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2131630127414976777"]
fetched_at: "2026-12-27T13:14:26.389997+00:00"
---

# Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation

## テーマ

- Qwen-SVGが、画像・動画・テキスト・音声を編集可能なコードで表現し、統一的なコード生成として扱う手法を説明する論文。

## 著者の主張

- 論文では、CodeImageはパスやグラデーション、CodeVideoはオブジェクトの動き、CodeLanguageは文字や字形をコードで表現すると説明している。CodeAudioは重なり合う短い音声フレームを窓付き余弦成分などで記述し、JavaScriptレンダラーが波形を合成する。例として16 kHz・N=512の設定では、窓幅64 ms、ホップ32 msとしている。著者らは9種類のタスクで統一的なコード生成を示したと報告している。

## 裏取り・注意点

- 上記の表現方式、設定、タスク数は論文本文で確認した著者の説明・報告であり、独立した実機検証ではない。論文には字幕テキスト、SVGパス、CSSキーフレーム、音声係数の編集例も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: [arXiv論文ページ](https://arxiv.org/abs/2612.15631) / [論文本文](https://arxiv.org/html/2612.15631v1)。

## 変更履歴

- 2026-12-27: 初回登録

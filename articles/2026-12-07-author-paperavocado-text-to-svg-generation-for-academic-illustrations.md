---
name: "PaperAvocado: Text-to-SVG Generation for Academic Illustrations"
genre: "article"
url: "https://arxiv.org/abs/2612.11037"
published: "2026-12-07"
flags: []
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2130979589279428831"]
fetched_at: "2026-12-28T02:30:51.564569+00:00"
---

# PaperAvocado: Text-to-SVG Generation for Academic Illustrations

## テーマ

- 文章から編集可能な学術図解SVGを生成するPaperAvocadoの表現方式と学習・評価を説明する論文。3D形状やBlender素材ではなく、ベクター図解生成が対象。

## 著者の主張

- 論文は、Port-Contracted Container-Tree表現で局所的なレイアウトを扱い、決定的なコネクタ生成を行うと説明する。また、視覚評価モデルの選好を報酬へ変換するCentered Visual True-False Marginを提案。著者らの報告では、Text2SVG-BenchでPaperAvocado-9Bの総合スコアは54.56、ポート接続率は100%、PaperBananaBenchでは総合スコア65.8、レンダリング成功率97.95%。これらは論文内の評価結果であり、独立実測としては確認していない。

## 裏取り・注意点

- 論文ページには2026-12-07の投稿日と2026-12-08改訂が表示されている。投稿にある公式モデル、GGUF量子化版、Text2SVGデータセットへのリンクも確認対象として提示されているが、ここで記載した性能値は論文著者の報告に限る。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・要旨・投稿履歴: https://arxiv.org/abs/2612.11037
投稿に記載されたGGUF配布ページ: https://huggingface.co/mradermacher/PaperAvocado-9B-GGUF

## 変更履歴

- 2026-12-28: 初回登録

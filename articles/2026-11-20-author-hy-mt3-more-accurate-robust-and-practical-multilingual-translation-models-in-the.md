---
name: "Hy-MT3: More Accurate, Robust and Practical Multilingual Translation Models in the Wild"
genre: "article"
url: "https://arxiv.org/abs/2611.27673"
published: "2026-11-20"
flags: []
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/TencentAI_News/status/2125177755943960580"]
fetched_at: "2026-12-28T02:37:00.811063+00:00"
---

# Hy-MT3: More Accurate, Robust and Practical Multilingual Translation Models in the Wild

## テーマ

- Hy-MT3の1.8B、7B、30B-A3Bモデルと、翻訳評価用のTransRubricを紹介する技術論文。一般翻訳、実世界の翻訳、指示追従、ゲーム翻訳、OCRを経由した画像翻訳を評価対象として扱う。

## 著者の主張

- 論文では、Hy-MT3-30B-A3Bは推論時に3Bパラメータを活性化し、非thinking設定で評価対象モデル中の総合性能が最も高かったと報告している。Hy-MT2との比較では、実世界シナリオデータにおける誤訳を含むサンプルの割合が43%、省略・追加が74%、指示追従エラーが40%減少し、対応言語が38から102に増えたとしている。TransRubricは、翻訳文を正確性・完全性・用語・指示追従などの観点で採点するLLM判定の評価スイートとして説明されている。

## 裏取り・注意点

- 論文本文には評価セット、比較条件、採点方法と結果表が掲載されている。これらの性能値は論文著者らによる実験報告であり、独立した再現確認ではない。論文の対応言語一覧には日本語が含まれる。

対応言語: 論文の付録AにHy-MT3の対応言語として102言語を掲載。翻訳モデルの入力・出力言語の対応として記載されており、モデル版・方向ごとの個別性能を保証する記述ではない。（出典: https://arxiv.org/html/2611.27673）
日本語対応: Hy-MT3の対応言語一覧に日本語（Japanese、ja）を含む。（出典: https://arxiv.org/html/2611.27673）

## 出典

- arXiv論文ページおよび論文本文（v2）。

## 変更履歴

- 2026-12-28: 初回登録

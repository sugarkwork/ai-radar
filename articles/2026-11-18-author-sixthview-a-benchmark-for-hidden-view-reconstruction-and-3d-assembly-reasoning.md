---
name: "SixthView: A Benchmark for Hidden-View Reconstruction and 3D Assembly Reasoning"
genre: "eval"
url: "https://arxiv.org/abs/2611.23891"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "論文は602例と記載する一方、公式配布READMEのinputs.jsonlとgolden.jsonlは各604行と記載。件数差の理由は確認できていない。論文記載のモデル比較結果は著者らの実験報告であり、ここでは独立再現していない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124231122083037620"]
fetched_at: "2026-12-26T15:39:45.385622+00:00"
---

# SixthView: A Benchmark for Hidden-View Reconstruction and 3D Assembly Reasoning

## テーマ

- SixthViewは、組み立て済みブロックの5方向の観測と部品情報から、見えていない第6面を部品ラベルのグリッドとして予測させる視覚言語モデル向けベンチマーク。部品形状を正確な座標テキストで与える条件と、画像から形状を読み取る条件を比べる。

## 著者の主張

- 著者らは、完了評価のある552例で、画像パネルに正確な部品形状テキストを追加すると完全一致精度がモデルにより19.7〜63.0ポイント上がり、正確なテキストに画像を加えた変化は−0.5〜+2.1ポイントだったと報告。画像を別パネルで提示した条件は、1枚にまとめた条件より6.7〜11.1ポイント高かった。

## 裏取り・注意点

- 論文本文では602アセンブリを対象とし、正確な形状と5つのラベルグリッドを与える条件について、整合する配置が複数あっても隠れた面の答えが一致することを全例で検証したと説明する。画像だけの条件は部品形状の復元を要し、同じ保証の対象外。公式配布READMEにはinputs.jsonlとgolden.jsonlが各604行、画像11,634枚とあるため、論文の602例との件数差は未解決。README記載の手順は、inputs.jsonlの画像パスをbenchmark/基準で解決し、golden.jsonlとidで結合して回答を評価する方法。配布物のライセンスはCC BY-NC 4.0で、帰属表示と変更表示が必要な非商用利用条件。結果は著者らの報告で、独立した再現確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文・公開日: https://arxiv.org/abs/2611.23891
論文本文: https://arxiv.org/html/2611.23891v1
公式配布README・利用方法・ライセンス: https://github.com/facebookresearch/sixthview_benchmark

## 変更履歴

- 2026-12-26: 初回登録

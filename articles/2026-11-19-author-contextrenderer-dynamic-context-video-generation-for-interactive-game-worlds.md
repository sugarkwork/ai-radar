---
name: "ContextRenderer: Dynamic-Context Video Generation for Interactive Game Worlds"
genre: "article"
url: "https://arxiv.org/abs/2611.25838"
published: "2026-11-19"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2124435218371432629"]
fetched_at: "2026-12-26T23:42:06.351212+00:00"
---

# ContextRenderer: Dynamic-Context Video Generation for Interactive Game Worlds

## テーマ

- インタラクティブなゲーム世界を動画として逐次描画する研究。ゲームエンジン側が供給するプロキシ映像などを入力にし、プロンプトや対象人物の参照をチャンクごとに更新しながら、生成履歴との連続性を保つことを目指す。

## 著者の主張

- 論文では、Dynamic-Context Learning（DCL）でチャンク単位の条件更新を学習し、Recurrent History Compression（RHC）で生成済み映像の履歴を限られたトークン数に圧縮すると説明している。Cross-Representation Flow Alignment（CRFA）は、異なるプロキシ表現を共有再構成映像を介して結び付ける学習方式として提示されている。著者らはWorldPrismを20K超の保持クリップからなるデータセットとし、本文では11Kのプロキシクリップ、9Kのターゲット変種、150超の視覚スタイルを報告している。また、評価実験と、条件を途中で変更する長時間の定性的な例を報告している。これらは論文著者による説明・実験報告であり、独立した再現確認ではない。

## 裏取り・注意点

- arXiv掲載の論文要旨・本文で手法、データセット、実験の説明を確認。論文に記された構成や結果を紹介する研究記事として登録する。個別環境での実用性や再現性は未確認であり、論文の報告を独立実測として扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: https://arxiv.org/abs/2611.25838

## 変更履歴

- 2026-12-26: 初回登録

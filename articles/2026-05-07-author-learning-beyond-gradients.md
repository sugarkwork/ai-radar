---
name: "Learning Beyond Gradients"
genre: "article"
url: "https://trinkle23897.github.io/learning-beyond-gradients/"
published: "2026-05-07"
flags: []
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/sjtuaiquant/status/2138063150792757302"]
fetched_at: "2026-12-30T02:26:18.517329+00:00"
---

# Learning Beyond Gradients

## テーマ

- コーディングエージェントが環境からのフィードバックを読み、プログラムの方策やテストなどを更新する「Heuristic Learning」を提案する技術記事。著者はJiayi Weng。

## 著者の主張

- 著者は、報酬、ログ、テスト、動画、リプレイなどを基に方策コードや状態検出器、設定、記憶を反復的に修正する方法を説明している。失敗事例をテストや実験記録として残し、局所的な修正を整理する運用を提案する。Breakout、Ant、Atari 57などの実験結果と再現用コマンドも掲載している。

## 裏取り・注意点

- unverified：記事の手順や実験の実用性・再現性は実機で確認していない。スコアや有効性は著者による報告であり、独立した実測ではない。著者は、Breakoutの画像入力版の14,504ステップはRAM版で得た構造を移植した後の予算であり、ゼロからの探索費用ではないと説明している。またAtari 57の比較にはエージェントのログ読解やコード生成などの計算コストが含まれず、総計算量の厳密な比較ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者の記事：https://trinkle23897.github.io/learning-beyond-gradients/

## 変更履歴

- 2026-12-30: 初回登録

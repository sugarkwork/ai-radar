---
name: "WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models"
genre: "article"
url: "https://arxiv.org/abs/2612.13168"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "論文およびプロジェクトページに基づく著者らの報告であり、ここでは独立した実機再現・検証をしていない。対象は互換性のあるreference-to-videoインターフェースと論文で評価したモデル・ベンチマークに限られる。プロジェクトページではコードはComing soon。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2131094095409955085"]
fetched_at: "2026-12-27T23:49:47.963491+00:00"
---

# WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models

## テーマ

- WorldRehearsalは、動画世界モデルの指示追従とシーン再訪時の一貫性を補助する、追加学習なしの外部エージェント方式。

## 著者の主張

- 著者らの説明では、エージェントが構造化された空間状態と過去の観測記録を保持し、指示を動作計画に変換して空間参照画像とプロンプトを作成する。凍結した動画生成モデルが次の映像を生成し、その出力をエージェントが観測して状態と記憶を更新する。5つのバックボーンを用いた評価で、WBench navigationは平均15.89ポイント、WorldMark navigationは平均47.78ポイント、WorldMark Revisit-Zは65.51ポイント改善したと論文は報告している。これらは著者らの評価結果であり、一般的な実運用での効果を保証するものではない。

## 裏取り・注意点

- 一次資料としてarXiv掲載の論文本体と著者らのプロジェクトページを確認。論文には手法、実装上の補足、評価設定と結果が記載されている。プロジェクトページには空間参照と生成映像の比較例があり、コードはComing soonと表示されている。動作にはreference-to-video対応の生成器が必要で、論文の結果は記載されたバックボーンとベンチマークの範囲に限られる。独立した再現性や実用時の性能は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [論文（arXiv）](https://arxiv.org/abs/2612.13168) / [論文本文（HTML）](https://arxiv.org/html/2612.13168) / [著者らのプロジェクトページ](https://worldrehearsal.github.io/)

## 変更履歴

- 2026-12-28: 初回登録

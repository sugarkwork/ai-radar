---
name: "Fine-Tuning Creates Confident Errors: Clarification Failure in Bengali - English Agricultural Question Answering"
genre: "eval"
url: "https://arxiv.org/abs/2612.41120"
published: "2026-11-15"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2136366856927662087"]
fetched_at: "2026-12-25T08:06:43.547701+00:00"
---

# Fine-Tuning Creates Confident Errors: Clarification Failure in Bengali - English Agricultural Question Answering

## テーマ

- ベンガル語・英語の灌漑QAで、微調整による数値精度の変化と、不完全な質問に対する確認質問の発生を評価する研究。

## 著者の主張

- 著者によると、4モデルを3シードで微調整した結果、単一作物116問の許容誤差±0.1 mm以内の精度は0.0〜3.4%から38.8〜69.3%に向上した。一方、不完全・曖昧な68問では、通常の微調整12実行で不足入力を正しく指定する確認質問が得られなかった。確認質問の学習例300件を追加すると、必要な情報を明示した確認質問は29.4〜38.2%となった。

## 裏取り・注意点

- arXivの概要で実験条件と数値を確認。数値は著者の評価器による報告。著者5名による800出力の評価も報告されているが、参照情報を見ながらの判定であり、現場での妥当性は未確認。数値精度に関する差は有意でなかったものの、同等性は確立されていない。灌漑助言の実運用上の安全性を示す結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv:2612.41120v1。Awsaf Muntakimほか、2026年11月15日投稿。https://arxiv.org/abs/2612.41120

## 変更履歴

- 2026-12-25: 初回登録

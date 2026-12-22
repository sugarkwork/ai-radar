---
name: "Granite Switch 4.1.2: Augmenting Frontier Models with Granite Switch"
genre: "article"
url: "https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/OLDPANN/status/2134923227327861231"]
fetched_at: "2026-12-21T14:03:01.862176+00:00"
---

# Granite Switch 4.1.2: Augmenting Frontier Models with Granite Switch

## テーマ

- IBM Granite Switch 4.1.2のDecisionアダプター、AskIBMでのルーティング実験、Claudeなどのツール呼び出し対応モデルからMCP経由で質問の明確化・回答可能性判定・幻覚検出・引用生成を利用する構成を紹介する。vLLMの /v1/systemone に状態とラベル付き質問を渡し、各選択肢の確率を取得する方法も説明している。

## 著者の主張

- IBMによると、Jev Decision Indexは30Bで53.8から67.6、8Bで48.2から64.4に改善した。AskIBMの未学習1,000ターンではルーターがClaudeと85%一致したという。3アダプター構成の実験ではモデル規模の増加が約3.5%、ターン中央値が3.65秒だったと報告している。507件の複数ターン会話を使った評価では、曖昧な78件のうち確認質問を行った件数が31件から67件になったという。

## 裏取り・注意点

- 数値はIBMの報告であり、独立実測は未実施。AskIBMの8.5秒は本番のClaudeルーティング呼び出しの中央値、3.65秒は実験室での3アダプター構成のターン中央値で、測定条件が異なる。追加の高速アクションとルーターは独自データで微調整した構成であり、標準配布モデルだけで同じ結果が得られるとは確認できない。記事のMCP構成と利用手順の実用・再現性はunverified。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- IBM公式記事：https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2
関連モデルカード：https://huggingface.co/ibm-granite/granite-switch-4.1-30b

## 変更履歴

- 2026-12-22: 初回登録

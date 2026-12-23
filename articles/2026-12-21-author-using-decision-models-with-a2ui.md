---
name: "Using decision models with A2UI"
genre: "article"
url: "https://developers.googleblog.com/using-decision-models-with-a2ui/"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "93.8%の通過率、入力トークン12分の1、JevとGemini Decision 2の中央値などは記事著者が記載したテスト結果で、独立検証や再現条件の詳細はこの記事だけでは確認できない。実用環境での効果・再現性は未確認（unverified）。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135340423233343977"]
fetched_at: "2026-12-23T01:42:55.309821+00:00"
---

# Using decision models with A2UI

## テーマ

- A2UI Agent SDKに意思決定モデルを組み合わせ、事前登録した画面テンプレートやコンポーネントの選択を意思決定モデルに任せ、文章内容はLLMに任せる設計を紹介する。対象はA2UI Agent SDKのPython拡張パッケージ a2ui-agent-experimental。

## 著者の主張

- 記事では、意思決定モデルが型付き質問をまとめて処理し、回答確率が閾値を超えた場合に画面構造の選択へ使うと説明している。テンプレートに当てはまらない場合や確信度が閾値に届かない場合は、既存のA2UI Express経路へフォールバックする。著者は16種の構造化画面でA2UI Expressと同数の93.8%を通過し、入力トークンを12分の1にしたと報告。またTypeaheadサンプルの30バッチ測定として、約5問のバッチの中央値をJevで113 ms、gemini-decision-2で317 msと記載している。これらは記事著者の説明・テスト結果であり、独立実測ではない。

## 裏取り・注意点

- 公式記事には各戦略の役割とフォールバック条件が記載され、DecisionCascadeRouterのテンプレート一致閾値は既定値0.7とされている。記事はCard DealerからTypeaheadへ進むQuickstartと、既存エージェントへの各戦略の追加ガイドを案内している。この記事自体を出典とするナレッジ登録であり、パッケージの実行、性能結果の独立検証、環境別の再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google Developers Blog, “Using decision models with A2UI” (2026-12-21): https://developers.googleblog.com/using-decision-models-with-a2ui/

## 変更履歴

- 2026-12-23: 初回登録

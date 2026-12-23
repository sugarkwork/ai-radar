---
name: "Mobile AI Factory: Building Specialized Language Models for Your Mobile Device"
genre: "article"
url: "https://arxiv.org/pdf/2611.13509"
published: "2026-11-10"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122798195780571559"]
fetched_at: "2026-12-23T06:26:45.149540+00:00"
---

# Mobile AI Factory: Building Specialized Language Models for Your Mobile Device

## テーマ

- 対象タスクとスマートフォンに合わせ、小型言語モデルを微調整・量子化し、端末の要件を満たす構成を探索する Mobile AI Factory の研究論文。

## 著者の主張

- 著者らの説明では、オーケストレーターが各反復でハイパーパラメーター調整、利用可能な実データの追加、失敗カテゴリを狙った合成例の生成のいずれかを選びます。精度が下がる変更は最良モデルへロールバックし、小さいモデルから探索します。対象端末で推論速度、ピークメモリ、エネルギーを計測し、その端末の要件を満たす候補に探索を絞ります。著者らは10タスク・4台のAndroid端末で評価し、未見テストセットで5タスクにおいて5例提示の大規模モデル2種を上回り、3タスクで同等だったと報告しています。これらは論文中の著者報告です。

## 裏取り・注意点

- 論文本文に、データ準備、微調整と評価、次の介入の選択、精度低下時のロールバック、端末プロファイルを用いたモデル・実行構成の選択が記載されています。論文は実装コードの案内先としてGitHubリポジトリを示しています。リポジトリの内容や論文中の実験結果は独立に検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文PDF: https://arxiv.org/pdf/2611.13509
論文詳細・公開日: https://arxiv.org/abs/2611.13509

## 変更履歴

- 2026-12-23: 初回登録

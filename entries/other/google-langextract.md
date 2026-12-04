---
name: "LangExtract"
genre: "other"
url: "https://github.com/google/langextract"
repo: "google/langextract"
flags: ["unverified"]
risk_notes: "提示されたREADMEでは、日本語を含む対応言語の範囲は確認できない。"
stars: 39451
forks: 2774
open_issues: 149
size_kb: 13334
language: "Python"
created: "2025-07-08"
updated: "2026-12-01"
archived: false
license: "Apache-2.0"
commits_30d: 27
commits_90d: 53
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/jackluos3lpo/status/2128044576112038355"]
fetched_at: "2026-12-03T03:48:51.787484+00:00"
---

# LangExtract

## 出来ること

- ユーザー定義の指示に従い、非構造化テキストから情報を構造化して抽出する。抽出結果を原文中の位置に対応づけて可視化できる。長文向けにテキスト分割、並列処理、複数パスを用いる方法をREADMEで説明している。結果の精度は選択したLLMやタスクの複雑さ、指示、例に依存する。

## 目的・背景

- 臨床ノートやレポートなどの文書から情報を整理し、抽出データを元の文章と照合・確認しやすくすることを目的とする。

## 依存関係

- クラウドモデルを使う場合はAPIキーが必要。Geminiのほか、組み込みのOllamaインターフェースによるローカルモデル利用と、OpenAIモデル利用の項目がREADMEにある。

## 実行条件

- Pythonライブラリ。READMEの例では `langextract` をインポートし、`lx.extract` に入力テキスト、抽出指示、例、モデルIDを渡す。クラウドモデルの利用にはAPIキーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、抽出指示と `ExampleData` の例を定義し、入力テキストとともに `lx.extract` を呼び出す。結果は `lx.io.save_annotated_documents` でJSONLに保存し、`lx.visualize` でHTML可視化を生成できる。

## 変更履歴

- 2026-12-04: 初回登録

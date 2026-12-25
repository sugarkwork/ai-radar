---
name: "Introducing Tool Retrieval in the Gemini API"
genre: "article"
url: "https://x.com/i/article/2123474524809121792"
published: "2026-11-19"
author: "Google AI Studio"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/tetumemo/status/2123544412030722495"]
fetched_at: "2026-12-25T05:54:45.979742+00:00"
---

# Introducing Tool Retrieval in the Gemini API

## テーマ

- Gemini Interactions API の Tool Retrieval。ツール名と説明を先に提示し、必要になったツールの引数スキーマを読み込む仕組みを解説する。

## 著者の主張

- Google は、大規模なツール集合で入力トークンを抑え、ツール選択を改善することを狙うと説明している。サーバー側では tools に tool_search を追加し、対象ツールに defer_loading: true を設定する。クライアント側では execution: "client" を指定し、検索結果を function_result で返す。検索ごとに追加の往復が発生すると説明している。

## 裏取り・注意点

- 公式文書では v1beta の Interactions API 向けプレビューで、generateContent は非対応。公式記事は Gemini 3.6 以降を対象としている。遅延対象でも名前と説明はモデルに見える。公式記事によれば別料金はなく、検索の固定入力と読み込んだスキーマに通常のモデル料金が適用される。読み込んだスキーマは会話の残りでも入力課金の対象となる。削減幅は利用状況に依存し、実用・再現性は未確認。X の記事 URL は直接取得できず、同題・同内容の Google 公式記事と Google AI Studio の記事転載表示で照合した。公開日は Google 公式記事の表示に基づく。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google 公式記事 https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/ と公式技術文書 https://aistudio.google.com/docs/tool-retrieval を参照。掲載対象は指定された X 記事。

## 変更履歴

- 2026-12-25: 初回登録

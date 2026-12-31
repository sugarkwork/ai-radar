---
name: "Poison Valleys: Diagnosing Path-Dependent Failure in LLM Code Repair"
genre: "article"
url: "https://arxiv.org/abs/2610.21514"
published: "2026-10-15"
flags: ["unverified"]
risk_notes: "著者の評価は、2つの制御されたPython修復タスクと記載モデル設定に基づく。一般のリポジトリや実運用で同じ成功率・傾向になるかは論文内の実験では確認されていない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/arnaudmercier/status/2138458728290464033"]
fetched_at: "2026-12-31T05:07:25.012916+00:00"
---

# Poison Valleys: Diagnosing Path-Dependent Failure in LLM Code Repair

## テーマ

- コード修復エージェントに与える誤情報の内容と配置（バグ原因の仮説か、修正計画か）が、修復コードの成否や失敗パターンにどう関わるかを調査する研究。

## 著者の主張

- 著者は、実在するPythonコードベースに導入した2つの合成バグと19種類の誤解パターンで実験し、Claude Sonnet 5とGPT-5.6 Lunaでは、誤った情報を仮説に置いた条件より修正計画に置いた条件の平均修復成功率が低かったと報告する（75.4%から33.4%）。生成された修復のテスト失敗を分類し、繰り返し現れる失敗パターンを「Poison Valleys」と呼ぶ。著者は、仮説に同意できる場合もエージェントの計画をレビューする必要性を示すと述べている。

## 裏取り・注意点

- 論文本文に実験設計、モデル設定、2タスクの要件、評価テスト数、成功率の表が記載されている。評価対象はPersistQueueのバッチ処理とsource_filter付きDijkstra経路探索で、全ての修復が全テストに合格した場合を成功としている。論文自身が、単一プロンプトで複数段階の修復過程を近似したことやタスク数などの制約を挙げている。記載された数値は著者の実験報告であり、別環境での独立再現を意味しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文要旨・本文（v2）。

## 変更履歴

- 2026-12-31: 初回登録

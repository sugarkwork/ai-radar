---
name: "What if your data analytics agent can learn in between requests?"
genre: "article"
url: "https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "QubotはGitHub社内向けの仕組み。記事記載の評価結果（難問の精度が約20ポイント向上、応答時間に有意な増加なし）は著者の報告であり、独立検証ではない。記事には再現に必要な実装コード、完全な設定値、評価データの詳細は示されていないため、一般環境での実用性・再現性は未確認。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RealMarvelX/status/2138711195578208766"]
fetched_at: "2027-01-01T13:55:15.826531+00:00"
---

# What if your data analytics agent can learn in between requests?

## テーマ

- GitHub社内の分析エージェントQubotに、ユーザーのリクエスト間で知識を蓄積する2つの自動化ループを設ける方法。夜間に過去クエリを選別して検索可能なライブラリを作り、週次でエージェントのセッションログを分析して反復する失敗への修正を提案する。

## 著者の主張

- 著者によると、クエリ履歴ライブラリを有効にしたオフライン評価では、難問の正答率が約20ポイント上がり、応答時間に有意な増加はなかった。週次ループは繰り返す失敗パターンを検出し、スキル、エージェント指示、データカタログへの修正をPRとして提案する。これらは記事中の著者報告である。

## 裏取り・注意点

- 記事には再利用可能な知識を選ぶ原則（実行可能・一般化可能・既知でないこと）、クエリの形状フィルタリング、正規化によるフィンガープリント化、複数ユーザー・複数日での利用や鮮度・分析的複雑さ・コストを使った順位付け、週次ログ分析の流れが記載されている。出典はGitHub公式ブログの記事本文。記事記載の精度向上は著者の評価結果で、評価セット等の詳細や独立した再現結果は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Tobias Tschuemperlin, “What if your data analytics agent can learn in between requests?”, The GitHub Blog, 2026-12-22. https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/

## 変更履歴

- 2027-01-01: 初回登録

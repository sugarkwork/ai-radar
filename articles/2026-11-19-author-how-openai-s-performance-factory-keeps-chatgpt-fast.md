---
name: "How OpenAI’s Performance Factory keeps ChatGPT fast"
genre: "article"
url: "https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "unverified。記事はOpenAIによる自社システムの説明であり、記載された性能や精度は独立検証されていない。記事の手順を他環境で再現できるかも未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xClaudAI/status/2124939605090680892"]
fetched_at: "2026-12-27T16:42:05.344224+00:00"
---

# How OpenAI’s Performance Factory keeps ChatGPT fast

## テーマ

- Codexを使って性能劣化の調査、修正案の作成、デプロイ後の回復確認を進めるOpenAI社内のPerformance Factoryについて、構成と運用手順を紹介する技術記事。

## 著者の主張

- 著者らは、アラートを起点にエージェントが調査し、別セッションが診断を反証しようと試み、エンジニアが修正をレビュー・デプロイした後、エージェントが回復を確認する仕組みを説明している。記事によれば、Regression Workflowは3か月余りで1,700件超の調査を追跡し、600件超の根本原因を特定した。また、根本原因候補100件の手動レビューでは70%を正確と評価したという。これらは著者による社内運用の報告である。

## 裏取り・注意点

- 記事には、Markdownの指示と設定ファイルでワークフローを定義し、ディスパッチループが準備済みタスクへエージェントを割り当て、イベント通知後に作業を再開する構成が記載されている。調査では性能指標の変化時点と影響を受けたリクエストを調べ、デプロイや設定変更、コード、ログ、トレースを照合する。別のCodexセッションが反証や反実仮想を確認し、修正案もレビュー対象にする。社内システムの具体例であり、一般利用者向けの配布物や再現手順一式が公開されていることは記事から確認できない。精度・件数は独立実測ではなく著者の報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenAI公式技術記事「How OpenAI’s Performance Factory keeps ChatGPT fast」。

## 変更履歴

- 2026-12-27: 初回登録

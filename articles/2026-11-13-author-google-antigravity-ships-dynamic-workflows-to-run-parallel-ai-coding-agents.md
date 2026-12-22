---
name: "Google Antigravity Ships Dynamic Workflows to Run Parallel AI Coding Agents"
genre: "coding-agent"
url: "https://alphasignal.ai/news/google-antigravity-ships-dynamic-workflows-to-run-parallel-ai-coding-agents"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。記事はPro・Ultra向けと説明するが、確認時のGoogle公式文書は全プラン対応と記載している。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2121547361789059414"]
fetched_at: "2026-12-21T07:39:02.307241+00:00"
---

# Google Antigravity Ships Dynamic Workflows to Run Parallel AI Coding Agents

## テーマ

- AntigravityのDynamic Workflowsを使い、変更ファイルのレビューやテスト・修正を複数エージェントに分担させる手順。

## 著者の主張

- AlphaSignalは、生成されたPythonスクリプトで並列・逐次処理を制御し、構造化された結果を集められると説明する。記事は例外処理レビューの例を掲載している。公式文書の手順では、会話に `/run-workflow` と作業内容を入力し、生成スクリプトを確認して許可する。進捗から各エージェントの会話を開ける。再利用する場合はスクリプトを `.py` に保存して再実行を依頼する。

## 裏取り・注意点

- 公式文書は `parallel()`、`pipeline()`、JSON Schemaによる結果検証、分離されたGit worktreeを説明している。並列処理の一つが失敗すると残りはキャンセルされる。記事の対象プランの記述と現行公式文書には差がある。料金・利用枠の詳細は本調査では確定していない。実機での実行は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [AlphaSignal記事](https://alphasignal.ai/news/google-antigravity-ships-dynamic-workflows-to-run-parallel-ai-coding-agents)
[Google公式 Dynamic Workflows](https://antigravity.google/docs/dynamic-workflows/)

## 変更履歴

- 2026-12-22: 初回登録

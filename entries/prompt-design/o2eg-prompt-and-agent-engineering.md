---
name: "Prompt Engineering and Agentic Software Development"
genre: "prompt-design"
url: "https://github.com/O2eg/prompt-and-agent-engineering"
repo: "O2eg/prompt-and-agent-engineering"
license: "Apache-2.0"
stars: 1283
language: "Python"
created: "2026-12-10"
updated: "2026-12-20"
forks: 14
open_issues: 1
commits_30d: 37
commit_cadence: "daily"
commits_90d: 37
size_kb: 15102
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された教材の効果や比較方法は作者の説明であり、独立した実測結果としては確認していない。READMEに日本語版の記載はない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/TheArthiAI/status/2134917871612661774"]
fetched_at: "2026-12-22T07:58:44.615938+00:00"
---

# Prompt Engineering and Agentic Software Development

## 出来ること

- プロンプト設計、コーディングエージェント向けのプロジェクトルールやスキルの作成、タスク分割、テスト監査、独立レビュー、LLMアプリの品質評価について学ぶ教材。READMEでは、Codex CLI・Claude Code・Kimi Code CLI向けのスキル配置先と呼び出し例も案内している。

## 目的・背景

- エージェントを使った開発で、実装から独立レビュー、受け入れ確認までを扱い、手戻りを抑えるための技法を学べる実践ガイドとして紹介されている。効果の説明はリポジトリ作者によるもの。

## 依存関係

- READMEに依存関係の記載は確認できない。

## 実行条件

- 教材の閲覧に必要な環境条件はREADMEに記載されていない。スキルを試す手順では、対象クライアントのプロジェクト内の指定ディレクトリへスキルフォルダをコピーし、新しいセッションでコマンドを入力すると説明されている。

対応言語: 教材版としてREADMEに記載：英語、ロシア語、スペイン語、中国語（簡体字）、韓国語。これは教材の版の言語であり、エージェント機能の対応言語を示すものではない。（出典: https://github.com/O2eg/prompt-and-agent-engineering）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`skills/test-audit/`フォルダ全体をGitプロジェクトのルートから見たクライアント指定の場所へコピーし、新しいセッションで `$test-audit`（Codex CLI）、`/test-audit`（Claude Code）、または `/skill:test-audit`（Kimi Code CLI）を入力する。例の依頼は、添付ファイル数がちょうど10件のときに失敗を検出するテストを示すよう求め、ファイル変更を禁止している。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "BenchAuditor"
genre: "eval"
url: "https://github.com/Benchmarks-Last-Exam/BenchAuditor"
repo: "Benchmarks-Last-Exam/BenchAuditor"
license: "MIT"
stars: 116
language: "Python"
created: "2026-12-26"
updated: "2026-12-28"
forks: 3
open_issues: 2
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 18
size_kb: 1674
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録。実際の利用環境での再現性・有効性は独立確認していない。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/aiaicreate/status/2137589938552275133"]
fetched_at: "2026-12-29T03:55:29.008549+00:00"
---

# BenchAuditor

## 出来ること

- タスクの要求、実行環境、採点コードを照合し、採点ルールが有効な提出物を誤って評価する可能性や、記録された提出内容とスコアの対応を調べる。既存の提出物と採点記録を使った確認に対応し、ソースファイルだけから確認できる問題も調べられる。READMEは、判定を原資料と照合して確認し、根拠を報告書に記録する手順を説明している。

## 目的・背景

- ベンチマークのスコアがタスクの要求を適切に反映しているか、採点コードを監査するためのオープンソースAgent Skill。READMEでは、実行済みのタスクを再実行せずに採点記録と提出物を調べる用途を示している。

## 依存関係

- スクリプトはPython標準ライブラリのみを使うとREADMEに記載。インストール例のskills CLIにはNode.js 22.20以降とGitアクセスが必要。対応Agentは、ファイルの読み書きとPython 3.10以降の実行が可能であることが条件。Agentのモデル利用に伴うファイル送信や料金は利用するAgent側の条件による。

## 実行条件

- README記載の実行条件はPython 3.10以降。Agent Skillに対応し、ファイルを読み書きしてPythonを実行できるAgentが必要。推奨Agent名としてClaude Code、Cursor、Codex、Gemini CLI、GitHub Copilot、OpenCodeなどが挙げられている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトのルートで `npx skills add Benchmarks-Last-Exam/BenchAuditor` を実行し、`npx skills list` に `benchauditor` が表示されたら同じプロジェクトで新しいセッションを開始する。READMEのオフライン例では、インストール済みSkillの `examples/mini-bench/` を対象に、tasksとtracesだけを使って監査し、新しい根拠付きレポートを保存するようAgentに指示する。自分のベンチマークではタスク指示、参照回答、採点ルールと、利用可能なら対応する提出物・採点記録を指定する。

## 変更履歴

- 2026-12-29: 初回登録

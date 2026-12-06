---
name: "Autoresearch"
genre: "coding-agent"
url: "https://github.com/uditgoenka/autoresearch"
repo: "uditgoenka/autoresearch"
license: "MIT"
stars: 6907
language: "Shell"
created: "2026-03-13"
updated: "2026-12-01"
forks: 493
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 15
size_kb: 1110
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・対応範囲の独立検証は未実施。実用性と再現性は未確認。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/ruyi3699/status/2120806556040110564"]
fetched_at: "2026-12-06T10:42:44.314998+00:00"
---

# Autoresearch

## 出来ること

- READMEは、目標と機械的な指標を設定し、エージェントが反復的に変更・検証する仕組みとして説明している。各反復で1つの変更を行い、検証結果が改善すれば保持し、悪化すればgit revertする。結果はTSV形式で記録するとしている。README上の対応先はClaude Code、OpenCode、OpenAI Codex、pi、Muse。

## 目的・背景

- READMEはKarpathyのautoresearchに着想を得たプロジェクトと説明し、機械的な指標、制約された変更範囲、短時間の検証、自動ロールバックを応用する構想を掲げている。READMEが述べる効果や一般化の主張は独立実測ではない。

## 依存関係

- READMEの添付範囲では、必須依存関係の網羅的な一覧を確認できない。

## 実行条件

- READMEによれば、実行前に目標・機械的指標・変更可能なファイル範囲を定め、現状の検証でベースラインを作成して確認する。各コマンドには既定の反復回数があり、無制限実行は明示的な指定が必要とされる。フックの対応はClaude Codeとpiで説明され、OpenCode、Codex、Museにはフック同等機能の対応がないと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のループ手順：目標と測定可能な指標、変更可能範囲、検証方法を定め、現状を検証してベースラインを作る。エージェントは状態と履歴を確認し、1つの変更を行ってコミットし、テスト等の機械的検証を実行する。改善なら保持し、悪化ならrevertし、結果を記録して反復する。

## 変更履歴

- 2026-12-06: 初回登録

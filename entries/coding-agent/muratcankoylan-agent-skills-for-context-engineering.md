---
name: "Agent Skills for Context Engineering"
genre: "coding-agent"
url: "https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering"
repo: "muratcankoylan/Agent-Skills-for-Context-Engineering"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEに記載された機能・手順であり、実用上の効果や再現性は独立に確認していない。"
stars: 18583
forks: 1538
open_issues: 62
size_kb: 37947
language: "Python"
created: "2025-12-21"
updated: "2026-12-24"
archived: false
commits_30d: 8
commits_90d: 23
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136786709165543688"]
fetched_at: "2026-12-26T21:45:59.043041+00:00"
---

# Agent Skills for Context Engineering

## 出来ること

- READMEでは、エージェントの実行トレースとモデル入力を組み立てたコード、失敗したタスクを使って原因を調べ、ハーネスを変更して確認するスキル集として説明されている。コンテキストの再構成、検索漏れの診断、障害後の作業継続、評価、ツール設計などの手順が含まれる。

## 目的・背景

- エージェントが受け取った入力や実行中の状態をたどり、失敗の原因と安全に続けられる作業を見極めるための手順を提供する。READMEの例では、外部配信を止めた状態で通知処理の再試行を調べ、重複送信を防ぐ変更と未送信通知の継続を確認する課題を示している。

## 依存関係

- スキルの閲覧に調査サービスやモデルアカウントは不要とREADMEに記載。任意のリプレイ演習にはPython 3.10以降が必要。

## 実行条件

- スキルは展開したコレクションから個別に導入できる。READMEにはCodex、Claude Code、Cursor、カスタムハーネス向けの導入案内がある。任意のオフライン演習は展開フォルダーまたはチェックアウト内で `python3 replay.py` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従って利用環境向けの導入ガイドからスキルを導入し、失敗した実行のトレース、入力を組み立てたコード、失敗タスクをエージェントに渡して該当する手順を適用する。リプレイ演習を行う場合はPython 3.10以降で `python3 replay.py` を実行する。

## 変更履歴

- 2026-12-26: 初回登録

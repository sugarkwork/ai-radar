---
name: "Claude-OSINT"
genre: "coding-agent"
url: "https://github.com/elementalsouls/Claude-OSINT"
repo: "elementalsouls/Claude-OSINT"
license: "MIT"
stars: 3331
language: "Python"
created: "2026-04-26"
updated: "2026-10-20"
forks: 595
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 1520
archived: false
flags: ["unverified"]
risk_notes: "READMEは認可済みのレッドチームやバグバウンティでの利用を想定すると記載しています。攻撃面調査、秘密情報の検出、認証情報の検証などを含みます。記載された自己評価や実務カバー率は独立検証されていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2135699538803302801"]
fetched_at: "2026-12-24T05:14:55.905729+00:00"
---

# Claude-OSINT

## 出来ること

- Claude skills system向けの構造化されたSKILL.mdを提供し、OSINT・外部偵察の手法を案内するリポジトリです。READMEには組織の所有資産調査、メールドメインのセキュリティ評価、リスク定量化、継続的な露出監視、クラウド／SaaS露出、IDプロバイダー調査などのスキルが列挙されています。README記載では、攻撃面調査の手順、検索クエリ、正規表現、スコアリング、ツール参照などを扱います。

## 目的・背景

- READMEは、認可済みのレッドチームおよびバグバウンティ調査向けに、偵察手法をClaudeのスキルとして整理するプロジェクトと説明しています。READMEに記載された「56/56 PASS」「85–90% practitioner coverage」などはプロジェクト側の自己評価で、独立検証結果ではありません。

## 依存関係

- READMEはClaude skills system向けと説明し、`offensive-osint`内の`secret_scan.py`についてstdlib-onlyと記載しています。その他の実行時依存関係は、提示されたREADME本文からは確認できません。

## 実行条件

- READMEは各スキルを`~/.claude/skills/`へ配置するとClaudeが関連する語句で自動起動すると説明しています。OSや対応バージョンなどの詳細条件は、提示されたREADME本文からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明に従う場合は、利用するスキルディレクトリをClaude環境の`~/.claude/skills/`へ配置します。各スキルディレクトリには独自の`SKILL.md`と`README.md`があると記載されています。

## 変更履歴

- 2026-12-24: 初回登録

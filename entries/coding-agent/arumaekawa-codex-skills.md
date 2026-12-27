---
name: "codex-skills"
genre: "coding-agent"
url: "https://github.com/arumaekawa/codex-skills"
repo: "arumaekawa/codex-skills"
license: "MIT"
stars: 4
language: "Shell"
created: "2026-07-16"
updated: "2026-12-02"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 8
size_kb: 96
archived: false
flags: ["unverified"]
risk_notes: "READMEで自然言語の対応範囲、日本語対応、各スキルの外部依存関係は確認できない。個人Wikiの書き込み先は通常アクティブなプロジェクト領域の外で、READMEに設定手順が記載されている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hxsj64/status/2137121598272647622"]
fetched_at: "2026-12-27T10:36:37.024569+00:00"
---

# codex-skills

## 出来ること

- Codexの開発作業向けスキル、カスタムエージェント、AGENTS.mdテンプレートを一つのGitリポジトリで管理する。READMEでは、長期作業の計画、独立レビューを含む実装手順、デバッグ、Wikiへの知識記録などを案内している。

## 目的・背景

- AI/ML開発作業向けに、計画に沿った長期作業、独立レビューを含む実装、過剰な設計を避けるためのガードレールを提供する構成として説明されている。

## 依存関係

- READMEにスキル導入時はCodexのプラグインコマンドを使う手順がある。カスタムエージェントとAGENTS.mdテンプレートの導入にはリポジトリのチェックアウトと付属のinstall.shを使う。個人Wikiスキルには ~/agent-wiki/wiki の作成と、workspace-write利用時のCodex設定変更が案内されている。その他の依存関係はREADMEから確認できない。

## 実行条件

- スキル導入後に新しいCodexタスクを開始する手順が記載されている。READMEはOS別の条件や必要な実行環境を明記していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- スキルは `codex plugin marketplace add arumaekawa/codex-skills` の後に `codex plugin add codex-skills@codex-skills` を実行し、新しいCodexタスクを開始する。カスタムエージェントとテンプレートはリポジトリをcloneし、README記載の `./scripts/install.sh` コマンドで導入する。

## 変更履歴

- 2026-12-27: 初回登録

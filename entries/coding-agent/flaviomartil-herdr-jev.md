---
name: "Herdr-Jev"
genre: "coding-agent"
url: "https://github.com/flaviomartil/herdr-jev"
repo: "flaviomartil/herdr-jev"
license: "MIT"
stars: 290
language: "TypeScript"
created: "2026-09-18"
updated: "2026-12-24"
forks: 27
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 12679
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、非レビュー担当のワーカーは既定でYOLO／never-askモードです。対話承認を必須にする設定は HERDR_JEV_BYPASS=0 とされています。動作や安全性は独立確認していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2132105960273408305"]
fetched_at: "2026-12-27T02:33:40.437879+00:00"
---

# Herdr-Jev

## 出来ること

- READMEでは、Claude Code、Codex、Antigravity、Kimi、OpenCodeを対象に、Advisor／Reviewer／Implementer／Bulkの4段階へ各ターンを振り分ける機能を説明しています。クォータが少ない、または枯渇した場合の自動切替、設定時のハーネス間委譲、Claude Code向け表示機能やステータスラインも記載されています。これらはREADME上の説明で、独立した実機検証はありません。

## 目的・背景

- 作者は、複数のコーディングハーネスを使う際のモデル選択、クォータ切れ、並列サブエージェントの状況把握を支援する目的を説明しています。

## 依存関係

- READMEのクイックスタートは、リポジトリ内の `./scripts/install.sh`、`.env` の作成、`herdr-jev setup --schedule` の実行を案内しています。READMEは、APIキーなしでもローカルヒューリスティックによる振り分けを試せると説明しています。

## 実行条件

- READMEはClaude Code、Codex CLI、Antigravity、Kimi、OpenCodeを対象として記載しています。`TYPESAFE_API_KEY` がない場合はローカルヒューリスティックを使うとの説明があります。OS別の対応条件や各CLIのバージョン要件は、提示されたREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、(1) `./scripts/install.sh` を実行、(2) `cp .env.example .env` で環境設定を作成、(3) `herdr-jev setup --schedule` を実行、です。APIキーを設定する場合は `.env` に `TYPESAFE_API_KEY` を追加すると説明されています。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "Planning with Files for coding agents"
genre: "coding-agent"
url: "https://github.com/OthmanAdi/planning-with-files"
repo: "OthmanAdi/planning-with-files"
license: "MIT"
stars: 28733
language: "Shell"
created: "2026-01-03"
updated: "2026-12-21"
forks: 2373
open_issues: 8
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 33830
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RealMarvelX/status/2135465994684624936"]
fetched_at: "2026-12-23T03:38:11.026584+00:00"
---

# Planning with Files for coding agents

## 出来ること

- 公式READMEによると、`task_plan.md` に目標・制約・次の手順、`findings.md` に決定事項と理由、`progress.md` に実行した確認・失敗・確認した版を記録し、コーディングエージェントのコンテキストドリフトや計画の逸脱を抑えるためのスキル。READMEは、Agent Skills standardを通じて60以上のエージェントで動作し、Claude Code、Codex CLI、Qoder CLI、Pi、Hermes Agent、OpenCode、DeepSeek Harnessにネイティブ統合すると説明している。

## 目的・背景

- READMEでは、会話が長くなった際の要件忘れや、以前の要件を新しい依頼が置き換えてしまう問題への対策として、要件と確認方法をプロジェクト内のファイルに残すことを説明している。完了報告の根拠や古くなったテストを確認する任意のverification guardも案内している。これはREADME記載の目的・機能説明であり、独立した実測結果ではない。

## 依存関係

- READMEで確認できる範囲では、Agent Skills standardを通じた利用と、ホスト別のネイティブ統合が案内されている。追加の依存パッケージは添付README本文から確認できない。

## 実行条件

- READMEはClaude Code、Codex CLI、Qoder CLI、Pi、Hermes Agent、OpenCode、DeepSeek Harnessをネイティブ統合先として挙げ、Agent Skills standard経由で60以上のエージェントに対応すると説明している。具体的なOSやバージョン条件は添付README本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明に沿って、プロジェクト内に `task_plan.md`（目標・制約・次の手順）、`findings.md`（決定事項と理由）、`progress.md`（実施した確認・失敗・確認した版）を記録する。要件ごとに、見落としがあれば失敗する確認方法を残す。対応ホストでは有効なフックが選択した計画を会話に戻し、任意のverification guardで記録済みの証拠が最新か確認できる。インストールの具体的なコマンドは添付README本文に含まれていない。

## 変更履歴

- 2026-12-23: 初回登録

---
name: "Product Manager Skills"
genre: "agent-framework"
url: "https://github.com/deanpeters/Product-Manager-Skills"
repo: "deanpeters/Product-Manager-Skills"
license: "unknown"
stars: 8478
language: "HTML"
created: "2026-02-05"
updated: "2026-12-11"
forks: 1012
open_issues: 5
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 36
size_kb: 11254
archived: false
flags: ["unverified"]
risk_notes: "READMEのバナーは CC BY-NC-SA 4.0 と記載する一方、GitHub APIのライセンス情報は unknown。適用範囲や各スキルの利用条件は確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131713262043435097"]
fetched_at: "2026-12-27T11:10:52.380594+00:00"
---

# Product Manager Skills

## 出来ること

- READMEでは97個のPM向けスキルと6つのコマンドワークフローを案内。例としてPRD作成、ステークホルダーマッピング、競合調査、優先順位付けなどを挙げている。

## 目的・背景

- 作者は、共有コンテキストなしでAIにPM業務を頼むと一般的で実務に使いにくい出力になりやすいとして、各フレームワークの考え方や失敗しやすい点を含むスキル集を作ったと説明している。効果の独立検証は確認していない。

## 依存関係

- READMEに特定の必須依存関係の記載は確認できない。

## 実行条件

- READMEはClaude、Claude Code、Codex、OpenCodeなどでの利用方法を案内している。Codex用ZIPは `.agents/skills` と `AGENTS.md` を導入すると記載。必要な各環境のバージョン条件はREADME抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: GitHub Releasesからstarter packをダウンロードして展開し、Claudeの Settings → Capabilities → Skills から個別のskill ZIPをアップロードする。Claude Codeでは `/plugin marketplace add deanpeters/Product-Manager-Skills` の後、`/plugin install product-manager-skills@pm-skills` を実行する。Codex向けには `pm-skills-codex.zip` を案内している。

## 変更履歴

- 2026-12-27: 初回登録

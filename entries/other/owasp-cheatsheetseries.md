---
name: "OWASP Cheat Sheet Series"
genre: "other"
url: "https://github.com/OWASP/CheatSheetSeries"
repo: "OWASP/CheatSheetSeries"
stars: 34658
forks: 4870
open_issues: 28
size_kb: 3177298
language: "JavaScript"
created: "2018-12-21"
updated: "2026-12-27"
archived: false
license: "CC-BY-SA-4.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131641449523400874"]
fetched_at: "2026-12-27T11:54:31.702922+00:00"
---

# OWASP Cheat Sheet Series

## 出来ること

- アプリケーションを安全にするためのセキュリティ実践をまとめたOWASP Cheat Sheet Series。READMEは、チートシートの参照先として公式サイトを案内している。

## 目的・背景

- アプリケーションを構築する人向けに、セキュリティの実践方法を提供するプロジェクト。

## 依存関係

- READMEにはローカルビルド用にPython 3.xの表示があり、生成・配信には`make generate-site`と`make serve`を案内。Markdownと用語のlintにはnpmスクリプトを案内しているが、依存パッケージの詳細はREADME本文から確認できない。

## 実行条件

- ローカルでは`make generate-site`でサイトを生成し、`make serve`でポート8000にバインドして配信する手順が記載されている。DockerまたはPodmanを使うコンテナビルド手順もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得後、READMEの案内に従い`make generate-site`、続けて`make serve`を実行する。チートシートの閲覧・参照先はREADME記載の公式サイト。

## 変更履歴

- 2026-12-27: 初回登録

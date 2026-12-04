---
name: "lencx-skills"
genre: "coding-agent"
url: "https://github.com/lencx/skills"
repo: "lencx/skills"
license: "MIT"
language: "Shell"
created: "2026-04-13"
updated: "2026-08-21"
archived: false
stars: 301
forks: 24
open_issues: 0
size_kb: 2158
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/lencx_/status/2126485811264934335"]
fetched_at: "2026-11-29T02:43:14.262264+00:00"
---

# lencx-skills

## 出来ること

- READMEによると、keelは新規・既存システムのアーキテクチャ設計、レビュー、ガバナンスを扱い、権限、所有者、契約、依存関係や状態の境界、復旧、構造変更、ドリフト、ガード、移行、削除を対象とする。coding-protocolは、リポジトリ作業をリスクに応じて進めるための手順と、コード根拠に基づくガードレールを扱う。

## 目的・背景

- READMEは、作者の実務経験から得た教訓を再現可能な実行手順にすることを目的として説明している。

## 依存関係

- READMEには、skills installerとして`npx skills@latest`を使う手順と、Codexのネイティブプラグインとして追加する手順が記載されている。個々のスキルの依存関係はREADMEに記載がない。

## 実行条件

- READMEには、skills installerとネイティブプラグインのどちらか一方を選ぶよう記載がある。両方を使うと各スキルが二重に利用可能になるとの説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexでskills installerを使う場合は`npx skills@latest add lencx/skills -a codex -g`。ネイティブプラグインを使う場合は`codex plugin marketplace add lencx/skills`の後に`codex plugin add lencx-skills@lencx`を実行する。

## 変更履歴

- 2026-12-04: 初回登録

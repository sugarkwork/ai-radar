---
name: "broomva/skills"
genre: "coding-agent"
url: "https://github.com/broomva/skills"
repo: "broomva/skills"
license: "MIT"
stars: 10
language: "Python"
created: "2026-03-17"
updated: "2026-12-22"
forks: 0
open_issues: 3
commits_30d: 60
commit_cadence: "daily"
commits_90d: 100
size_kb: 113805
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/X1Kafadzhy/status/2123137414768042128"]
fetched_at: "2026-12-24T11:16:08.487269+00:00"
---

# broomva/skills

## 出来ること

- Agent Skills仕様に沿ったスキルを収録し、skills.sh CLIから個別または一括で導入できる。Claude CodeおよびCodex向けのプラグインマーケットプレイスとしても利用できる。READMEでは126個のTier-2スキルとショーケース用レンダラーを収録すると説明している。

## 目的・背景

- スキルを23カテゴリに分けて収録し、リポジトリのREADMEを一覧・発見用の入口としている。

## 依存関係

- skills.sh CLIでカテゴリ階層のスキルを検出するにはv1.5.8以上が必要。READMEは、プラグイン経由で導入した一部スキルがスクリプトのパスを解決できない既知の制限も記載している。

## 実行条件

- skills.sh CLIでカテゴリ別スキルを導入する場合はv1.5.8以上。Claude Code・CodexではREADME記載のマーケットプレイス追加とプラグイン導入コマンドを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`npx skills add broomva/skills --list`で一覧を表示し、`npx skills add broomva/skills --skill handoff`のように名前を指定して導入する。

## 変更履歴

- 2026-12-24: 初回登録

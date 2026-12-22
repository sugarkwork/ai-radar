---
name: "Agent Skills"
genre: "agent-framework"
url: "https://github.com/moonlight-lupin/agent-skills"
repo: "moonlight-lupin/agent-skills"
stars: 147
forks: 25
open_issues: 1
size_kb: 3461
language: "Python"
created: "2026-07-08"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 52
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122540257069432836"]
fetched_at: "2026-12-22T13:55:21.025033+00:00"
---

# Agent Skills

## 出来ること

- 画像・短動画生成、出典付き調査、資料ベースのQ&A、ニュース定期配信、モデル比較、Web抽出、文書処理などのスキルを収録。各スキルは独立したフォルダに配置され、必要なものを選んで導入できる。

## 目的・背景

- Hermes Agent向けに整理された再利用可能なワークフロー集。作者は、他のエージェントでもツール名とスキル読み込み規約を調整すれば移植できると説明している。各環境での動作は未確認。

## 依存関係

- Hermesのweb_search、web_extract、terminal、delegate_task、cronjob等のツール構成とSKILL.md形式を前提とする。READMEではimage-studioにpexels-stock-photos、notebooklm-modeにlibrary-ragとdeep-researchなどの依存を記載。fal.aiやPexels APIを利用するスキルもある。

## 実行条件

- READMEのバッジはPython 3.11以上、ライセンスはMIT。OS要件は添付READMEの範囲では不明。他環境への移植にはツール名とローダー規約の調整が必要と作者は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリの分野別一覧から用途に合うスキルを選ぶ。2. 対象フォルダと依存スキルを確認する。3. Hermesのスキル読み込み規約に合わせて導入する。他のエージェントではツール名と読み込み規約を対応付ける。具体的な導入コマンドは添付READMEでは確認できない。

## 変更履歴

- 2026-12-22: 初回登録

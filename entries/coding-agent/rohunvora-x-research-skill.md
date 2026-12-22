---
name: "x-research"
genre: "coding-agent"
url: "https://github.com/rohunvora/x-research-skill"
repo: "rohunvora/x-research-skill"
license: "unknown"
stars: 1256
language: "TypeScript"
created: "2026-02-08"
updated: "2026-02-19"
forks: 114
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 68
archived: false
flags: ["unverified"]
risk_notes: "READMEの料金・費用見積もりは2026年2月時点の説明であり、現在の料金やアカウント条件は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135232109740761309"]
fetched_at: "2026-12-22T21:23:33.047087+00:00"
---

# x-research

## 出来ること

- READMEによると、X APIをCLIから利用して投稿検索、スレッド・単一投稿・プロフィールの取得、アカウントのウォッチリスト監視を行う。検索結果の並べ替え、期間や反応数による絞り込み、JSON・Markdown出力、検索結果の保存に対応すると説明されている。これらはREADME上の機能説明で、独立した動作検証はしていない。

## 目的・背景

- READMEは、curlコマンドを書かずにAIエージェントまたは利用者がターミナルからXを検索・監視し、出典付きの調査を行うためのツールと説明している。Claude CodeとOpenClaw向けの導入手順が掲載されている。

## 依存関係

- READMEに記載されたセットアップ要件はX API Bearer TokenとBun。トークンはX_BEARER_TOKEN環境変数、または~/.config/env/global.envに設定する手順が示されている。

## 実行条件

- READMEはClaude CodeまたはOpenClawのスキル配置先にリポジトリをcloneする方法を案内している。検索にはX APIアクセスとプリペイドクレジットが必要と記載。検索範囲は現状直近7日間のrecent searchで、読み取り専用と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude Code利用時はプロジェクト内の`.claude/skills`、OpenClaw利用時はworkspace内の`skills`にリポジトリを`x-research`としてcloneする。2. X Developer Portalで取得したBearer Tokenを`X_BEARER_TOKEN`に設定する。3. Bunをインストールする。4. `cd skills/x-research`の後、例として`bun run x-search.ts search "your query" --sort likes --limit 10`を実行する。READMEに記載された手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-22: 初回登録

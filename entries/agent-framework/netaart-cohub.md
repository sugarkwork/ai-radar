---
name: "Cohub"
genre: "agent-framework"
url: "https://github.com/netaart/cohub"
repo: "netaart/cohub"
license: "Apache-2.0"
stars: 596
language: "TypeScript"
created: "2026-03-05"
updated: "2026-12-28"
forks: 19
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 41861
archived: false
flags: ["unverified"]
risk_notes: "投稿者のMCP説明はREADMEで裏付けられず、READMEにはその仕組みの記載もありません。README記載のCohub概要・機能説明は作者による説明で、独立した実測ではありません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2137498046757790119"]
fetched_at: "2026-12-28T16:15:49.969307+00:00"
---

# Cohub

## 出来ること

- READMEはCohubを、人とエージェントがSpace内でアイデア、プロンプト、ファイルを扱い、共同で作成・保存・共有する場と説明しています。Web、モバイル、CLI、Discord、WeChatから利用でき、ゲーム、アプリ、メディア、オートメーションなどに使えるとも述べています。これらはREADMEの製品説明であり、独立した動作確認ではありません。

## 目的・背景

- READMEは、Spaceを人とエージェントが一緒に作業する場として紹介し、既存のcheckpointからSpaceをforkしたり、`@space`で別Spaceを文脈として参照したりできると説明しています。

## 依存関係

- READMEの開発手順は`pnpm install`と`pnpm dev`です。CLI利用には`npm install -g @neta-art/cohub-cli`が案内されています。READMEだけでは各環境の追加依存関係や対応バージョンは確認できません。

## 実行条件

- READMEにはWeb版へのサインイン、iOS・Androidアプリ、CLIの利用方法が記載されています。セルフホスト手順は`docs/self-hosting.md`を参照する構成ですが、この入力のREADME本文には詳細なOS・バージョン条件はありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Webは`cohub.live`を開いてサインインします。CLIは`npm install -g @neta-art/cohub-cli`の後に`cohub auth login`を実行します。開発時は`pnpm install`、続けて`pnpm dev`です。

## 変更履歴

- 2026-12-28: 初回登録

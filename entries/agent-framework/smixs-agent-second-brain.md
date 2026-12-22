---
name: "Agent Second Brain"
genre: "agent-framework"
url: "https://github.com/smixs/agent-second-brain"
repo: "smixs/agent-second-brain"
license: "MIT"
language: "Python"
created: "2025-12-26"
updated: "2026-12-12"
archived: false
flags: ["unverified"]
risk_notes: "READMEは「$5 VPS」「既存のClaudeサブスクリプション」「Deepgramでの音声文字起こし」に言及していますが、Deepgramの料金・利用条件や必要なアカウント条件は、確認できたREADME本文では特定できません。"
stars: 541
forks: 243
open_issues: 8
size_kb: 619
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135196877671092659"]
fetched_at: "2026-12-22T06:22:07.302850+00:00"
---

# Agent Second Brain

## 出来ること

- READMEによると、Telegramから音声、テキスト、写真、文書、動画、転送投稿などを受け取り、内容をObsidian vault内のMarkdownノートへ整理する常時稼働型のエージェントです。Claude Codeの対話セッションをtmux上で維持し、autographによる知識グラフ、リマインダーや定期処理を利用すると説明されています。これらはREADMEに記載された機能説明であり、独立した実機検証ではありません。

## 目的・背景

- 作者は、記録の整理に手間がかかると生産性システムが継続しにくいこと、個人のメモを外部SaaSへ送らず自分のサーバーとObsidian vaultで管理したいことを開発理由として説明しています。

## 依存関係

- READMEの構成説明ではTelegram botにaiogram、音声文字起こしにDeepgram、処理にClaude Code、永続セッションにtmux、保存先にObsidian vaultを使います。autographをメモリ層として利用すると記載されています。README本文で依存バージョンや全依存パッケージまでは確認できません。

## 実行条件

- READMEはPython 3.12以上と、サーバー上での24時間稼働を示しています。作者は$5 VPSと既存のClaudeサブスクリプションで動かす想定を説明しています。必要なOS、Deepgramの契約条件、各サービスの利用上限は確認できたREADME本文では特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Start here」では、新規VPSへのワンコマンド導入手順として「Quick start」を案内しています。具体的なコマンドは確認できたREADME本文に含まれていないため、ここでは記載しません。

## 変更履歴

- 2026-12-22: 初回登録

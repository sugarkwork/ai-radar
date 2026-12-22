---
name: "GAP — Grokbot And Pi"
genre: "coding-agent"
url: "https://github.com/Chasen-Liao/grokbot-and-pi"
repo: "Chasen-Liao/grokbot-and-pi"
license: "MIT"
stars: 28
language: "JavaScript"
created: "2026-11-11"
updated: "2026-11-11"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 2207
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・効果の記述は作者による説明です。実用性と再現性は独立確認していません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122223179514961943"]
fetched_at: "2026-12-21T17:10:27.047022+00:00"
---

# GAP — Grokbot And Pi

## 出来ること

- 公式READMEは、Grok Botが計画・検証を行い、同じコンピューター上のPi coding agentに重いコーディング、複数ファイル編集、長文書処理などを委任する構成を説明しています。タスク管理、接続の事前確認、アイドルタイムアウト、危険なコマンドへのガード、承認フローもREADMEに記載されています。これらは作者の説明で、独立した実動作確認はありません。

## 目的・背景

- READMEによると、Grok Botの利用枠を計画やレビューに回し、実作業をPiへ委任することを目的としています。Pi側では公式APIキー、独自リレー、Piの既定設定、プライベートゲートウェイなどを使えると説明されています。利用枠の節約効果や運用上の信頼性は独立確認していません。

## 依存関係

- READMEの手動導入手順ではNode.js 22以上とPi CLIを使います。Pi CLIは `npm i -g @earendil-works/pi-coding-agent` でインストールする例が掲載されています。

## 実行条件

- READMEは、BotとPiが同じクラウドLinuxマシン上で動作する構成を説明しています。Node.jsは22以上が手順上の条件です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入例：1) `node -v` でNode.js 22以上を確認し、`npm i -g @earendil-works/pi-coding-agent` でPi CLIを導入して `pi --version` を確認。2) `git clone https://github.com/Chasen-Liao/grokbot-and-pi /tmp/grokbot-and-pi`、`cd /tmp/grokbot-and-pi`、`./install.sh` を実行。3) 必要なら `export PATH="$HOME/tools/pi-call:$PATH"` を設定。4) `~/tools/pi-call/pi-task --help` を実行します。README掲載手順であり、再現性は未確認です。

## 変更履歴

- 2026-12-22: 初回登録

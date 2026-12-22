---
name: "Thenwise"
genre: "coding-agent"
url: "https://github.com/dheerajponnaganti/thenwise"
repo: "dheerajponnaganti/thenwise"
license: "Apache-2.0"
language: "TypeScript"
created: "2026-10-27"
updated: "2026-12-13"
forks: 3
open_issues: 2
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 100
size_kb: 7635
archived: false
flags: ["unverified"]
risk_notes: "回答精度、トークン削減、応答時間などの評価値はREADME掲載の作者側の測定結果で、独立検証は未確認です。"
stars: 38
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122254503424504097"]
fetched_at: "2026-12-21T19:56:58.040439+00:00"
---

# Thenwise

## 出来ること

- 公式READMEによると、ThenwiseはClaude Code、Copilot CLI、Codex、Antigravity、Cursor向けに、過去のチャット、コミット、プルリクエスト、ノートを共有するローカル記憶を提供します。判断理由や試行済みの方法、特定日時点の情報を、出典とともに検索する機能を説明しています。

## 目的・背景

- READMEでは、作業上の判断や失敗した試行が後から見つけにくくなり、エージェントが毎回ゼロから始める問題に対し、作業履歴を日付順に保持して必要な情報を呼び戻す目的を掲げています。

## 依存関係

- Node.js 22.16以降が必要とREADMEに記載されています。

## 実行条件

- README記載の対応OSはmacOS、Linux、Windowsです。利用するコーディングエージェントごとにプラグインを導入します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeではチャット内で `/plugin marketplace add dheerajponnaganti/thenwise`、続けて `/plugin install thenwise@thenwise` を実行し、終了後に新しいセッションを開始します。Codexでは端末で `codex plugin marketplace add dheerajponnaganti/thenwise`、`codex plugin add thenwise@thenwise` を実行し、`/hooks` でThenwiseのフックを信頼してから新しいセッションを開始します。READMEにはCopilot CLI、Antigravity、Cursor向けの手順も記載されています。

## 変更履歴

- 2026-12-22: 初回登録

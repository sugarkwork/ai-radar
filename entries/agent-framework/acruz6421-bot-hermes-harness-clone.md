---
name: "hermes-harness-clone"
genre: "agent-framework"
url: "https://github.com/acruz6421-bot/hermes-harness-clone"
repo: "acruz6421-bot/hermes-harness-clone"
license: "MIT"
stars: 7
language: "Python"
created: "2026-11-19"
updated: "2026-11-20"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 37
archived: false
flags: ["unverified"]
risk_notes: "Claude CodeとCodexのアダプターはREADMEでexperimentalかつend-to-end未テストとされている。機能や安全策はREADMEの説明に基づき、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124714583269015935"]
fetched_at: "2026-12-27T08:39:20.522820+00:00"
---

# hermes-harness-clone

## 出来ること

- Hermes AgentをAntigravity、Claude Code、Codexのコーディングハーネス内で利用し、Telegramから会話する構成を提供する。READMEによると、MCPツールでHermesのコアメモリや事実ストア、会話履歴、専門プロフィールを参照し、事実や作業メモを書き込み、Hermesのスケジューラーを操作できる。Telegramではトピックごとに会話を分けられる。Antigravityはstable・tested、Claude CodeとCodexはexperimental・end-to-end未テストと記載されている。

## 目的・背景

- READMEでは、ハーネスのモデルとHermesの記憶・プロフィール・プラグイン等を一つのエージェントとして組み合わせる目的を説明している。追加サーバーやベクトルDBを必要としないこと、Telegram用プロセスとハーネス起動のMCPサーバーで構成することも作者の説明による。

## 依存関係

- README記載の要件は、Hermes Agent、Python 3.10以降、利用するハーネスCLIへのログイン。holographic memory providerは推奨とされている。Telegram連携には新しいTelegram botのトークンとTelegram IDが必要。

## 実行条件

- README記載の手順は、リポジトリを取得して `python setup.py --harness antigravity`（または実験的な `claude` / `codex`）を実行し、Windowsでは `start_bridge.bat`、Linux/macOSでは `./start_bridge.sh` を起動する。Telegram botへ `/start` を送る。Antigravityではデスクトップアプリとの会話引き継ぎも案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動セットアップ例：`git clone https://github.com/acruz6421-bot/hermes-harness-clone`、`cd hermes-harness-clone`、`python setup.py --harness antigravity`、Windowsは `start_bridge.bat`、Linux/macOSは `./start_bridge.sh`。その後Telegram botへ `/start` を送る。

## 変更履歴

- 2026-12-27: 初回登録

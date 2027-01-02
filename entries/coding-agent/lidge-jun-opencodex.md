---
name: "OpenCodex"
genre: "coding-agent"
url: "https://github.com/lidge-jun/opencodex"
repo: "lidge-jun/opencodex"
license: "MIT"
stars: 19267
language: "TypeScript"
created: "2026-06-18"
updated: "2027-01-02"
forks: 1602
open_issues: 84
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 492002
archived: false
flags: ["unverified"]
risk_notes: "提供されたREADME本文では、Gemini 4 Hydrogenへの対応、配額・Token使用量・リクエストログの表示内容を確認できない。これらの投稿上の説明は未確認。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Chenfacai0/status/2129897961911988473"]
fetched_at: "2027-01-02T10:39:15.913151+00:00"
---

# OpenCodex

## 出来ること

- 公式READMEはOpenCodexを、コーディングツールとモデルプロバイダーの間に置くローカルゲートウェイとして説明している。Responses、Chat Completions、Anthropic Messages APIを受け付け、プロバイダー側のAPIに変換する。Codex接続はダッシュボードのRouteページでCodexスイッチを有効にする方法、または`ocx init`を実行する方法が記載されている。READMEには40以上の組み込みプロバイダーと、OpenAI互換エンドポイントの追加が記載されている。

## 目的・背景

- 利用するコーディングツールとモデルプロバイダーをローカルゲートウェイ経由で接続し、ツールの通常のワークフローからモデルを選べるようにするものとしてREADMEに説明されている。

## 依存関係

- CLIの個人向けインストール手順は`npm install -g --allow-scripts=bun @bitkyc08/opencodex`。READMEにはNode 18以上、Bunランタイムは自動で同梱されると記載されている。

## 実行条件

- README記載の基本手順はグローバルインストール後に`ocx start`を実行し、localhost:10100のプロキシとダッシュボードを使う。Codex連携にはダッシュボードでの有効化、または`ocx init`の手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install -g --allow-scripts=bun @bitkyc08/opencodex`を実行する。2. `ocx start`を実行する。3. ローカルのダッシュボードでプロバイダーとモデルを設定する。4. CodexのRouteスイッチを有効にするか、端末で`ocx init`を実行して接続する。

## 変更履歴

- 2027-01-02: 初回登録

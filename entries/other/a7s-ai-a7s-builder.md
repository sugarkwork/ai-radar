---
name: "A7s Builder"
genre: "other"
url: "https://github.com/A7s-AI/a7s-builder"
flags: ["unverified"]
risk_notes: "提供READMEの範囲ではNode.js・pnpmの必要バージョン、Cloudflareへの配置条件は不明。外部AIサービスの料金・利用条件は未確認。"
repo: "A7s-AI/a7s-builder"
stars: 804
forks: 359
open_issues: 5
size_kb: 39346
language: "TypeScript"
created: "2026-12-14"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 86
commits_90d: 86
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2134137906038002024"]
fetched_at: "2026-12-22T13:58:46.927585+00:00"
---

# A7s Builder

## 出来ること

- 作者の説明では、コーディングエージェントを使ったCloudflare向けAI製品開発の土台。管理画面の10種類のテーマ、DESIGN.mdカタログ、AI・決済などのサービス接続用インターフェースを提供する。

## 目的・背景

- 製品説明からポスターとナレーション・字幕付き15秒動画を生成する例を通じ、ローカルプレビューから製品開発を進める構成。

## 依存関係

- READMEではCloudflareへのホスティング依存を明記。AI、決済、メール、サンドボックス実行に個別のインターフェースがある。掲載プロバイダーの一部はアダプターが必要。

## 実行条件

- 作者はClaude Code、Codex、Orca、Antigravityでのローカルプレビューを案内している。Docker不要との記載がある。実行環境のバージョン指定は提供範囲にない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応するコーディングエージェントに、https://builder.a7s.ai/start.md を読み、製品説明からポスターとナレーション・字幕付き15秒動画を作成して、まずプレビューを表示するよう依頼する。テーマ変更には `pnpm run design:use -- <slug>` を使用する。

## 変更履歴

- 2026-12-22: 初回登録

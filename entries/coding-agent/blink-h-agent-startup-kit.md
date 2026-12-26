---
name: "agent-startup-kit"
genre: "coding-agent"
url: "https://github.com/Blink-h/agent-startup-kit"
repo: "Blink-h/agent-startup-kit"
license: "MIT"
stars: 206
language: "unknown"
created: "2026-04-17"
updated: "2026-07-22"
forks: 12
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1235
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応ツール・手順はリポジトリの説明に基づく。独立した動作検証は未実施。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xTekki/status/2133351470850339117"]
fetched_at: "2026-12-26T06:19:20.022244+00:00"
---

# agent-startup-kit

## 出来ること

- Claude Code と VS Code で利用するAIコーディング用ワークフローを収録。`ship-auth`（サインアップ、サインイン、パスワード再設定、メール確認、保護ページ）、`ship-billing`（料金ページ、チェックアウト、サブスクリプション状態、Webhook、完了・キャンセルページ）、`ship-landing`（ヒーロー、機能、FAQ、CTA、SEOメタデータ）の各スキルに、README、作業指示、チェックリストが含まれる。Next.js SaaSスターターテンプレートと変更前後の例も案内されている。

## 目的・背景

- 認証、課金、ランディングページ、プロジェクト構成などで繰り返すセットアップ作業を、再利用可能なAIコーディングワークフローにまとめることを目的としている。これはREADMEの説明であり、作業時間短縮などの効果は独立検証されていない。

## 依存関係

- READMEはClaude CodeまたはVS Codeを利用ツールとして挙げている。その他の依存関係はREADME本文に記載がない。

## 実行条件

- READMEの手順では、プロジェクトをClaude CodeまたはVS Codeで開き、対象スキルを選んで`skill.md`と`checklist.md`を参照し、既存構成を確認して小さな変更単位で作業する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. プロジェクトをClaude CodeまたはVS Codeで開く。
2. `ship-auth`、`ship-billing`、`ship-landing`から作業に合うスキルを選ぶ。
3. 該当する`skill.md`と`checklist.md`を読み、`examples/`の対応する変更前後例を確認する。
4. 既存構成を確認して、小さなステップで変更する。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "Claw Orchestrator"
genre: "agent-framework"
url: "https://github.com/Enderfga/claw-orchestrator"
repo: "Enderfga/claw-orchestrator"
license: "MIT"
stars: 679
language: "TypeScript"
created: "2026-01-30"
updated: "2026-12-24"
forks: 118
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 25952
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/TiagerBao/status/2133162862453608729"]
fetched_at: "2026-12-25T22:49:43.439076+00:00"
---

# Claw Orchestrator

## 出来ること

- 公式READMEによると、Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode、ACP対応Agent、リモートA2A Agentを、永続セッションとして単一APIの背後で動かせる。異なるエンジン間の作業委譲、別エンジンへの実行移管、利用上限到達時の引き継ぎ、受け入れ条件に基づく実行時検証、各ターンのモデル・トークン・費用・CLI版の記録を説明している。これらはREADMEに記載された機能であり、独立した実機検証結果ではない。

## 目的・背景

- 複数ベンダーのコーディングAgentを一つのランタイムから組み合わせ、Agent自身が書いていないチェックを通過した場合に実行を完了扱いにする構成を提供する、とREADMEは説明している。受け入れ条件の編集や、チェックを失敗できない状態にすることなどを検知して実行をrefutedにする仕組みも記載されている。

## 依存関係

- グローバル導入手順はnpmパッケージ「@enderfga/claw-orchestrator」を使用する。少なくとも一つの対応エンジンCLIが必要。READMEのQuick StartではNode 22以上と、claude、codex、agy、grok、opencodeのいずれかのCLIがインストール済みでログイン済みであることを要件としている。

## 実行条件

- README記載のQuick Start要件はNode 22以上、対応エンジンCLIのインストールとログイン。例では `clawo serve` でローカルランタイムとダッシュボードを `127.0.0.1:18796` で起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例:
```bash
npm install -g @enderfga/claw-orchestrator
clawo serve &
clawo solve "The test fails. Fix price.js." --codex --check "npm test" --check "node ../holdout/price.spec.mjs" --wait
clawo verify <runId>
clawo runs --since 1h
```
導入前提はNode 22以上と、インストール・ログイン済みの対応エンジンCLI。

## 変更履歴

- 2026-12-25: 初回登録

---
name: "Exact"
genre: "agent-framework"
url: "https://github.com/expo/exact"
repo: "expo/exact"
license: "MIT"
stars: 5409
language: "Rust"
created: "2026-11-02"
updated: "2026-11-30"
forks: 178
open_issues: 81
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 261392
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとpre-1.0で、パッケージ済みリリース、API安定性保証、後方互換性レイヤーはありません。チェックアウトからビルドする必要があります。README記載の性能・機能説明は独立実測ではありません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Ryrenz/status/2120321169907765576"]
fetched_at: "2026-11-30T22:15:33.261984+00:00"
---

# Exact

## 出来ること

- READMEでは、Web、iOS、macOS、Linux、Android向けにアプリを作れるframeworkと説明されています。Windowsはearly段階で、tvOS、watchOS、Android TV、ターミナル向けhostも記載されています。`scripts/agent.mjs` の操作で画面の確認や操作を行い、`bun exact.mjs verify` でビルドとテスト等を実行する構成が説明されています。

## 目的・背景

- READMEでは、coding agentが複数プラットフォーム上の実アプリをビルド・操作・検証できるよう、エージェントの作業ループを中心に設計したとしています。

## 依存関係

- READMEには、TypeScriptをネイティブではHermes上で実行し、Webではブラウザーエンジンを使うとの記載があります。その他の依存関係は、この資料からは確認できません。

## 実行条件

- READMEによるとpre-1.0で、パッケージ済みリリースはなく、リポジトリのチェックアウトからビルドします。API安定性保証と後方互換性レイヤーはありません。プラットフォーム別の詳細な環境要件は、提示されたREADME範囲からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEには `bun exact.mjs verify`（iOSでは `verify ios`）によるビルド・検証コマンドが記載されています。セットアップ手順の全体は提示されたREADME範囲から確認できません。

## 変更履歴

- 2026-12-04: 初回登録

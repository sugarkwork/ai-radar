---
name: "Salesforce Skills and Plugins Library"
genre: "coding-agent"
url: "https://github.com/forcedotcom/sf-skills"
repo: "forcedotcom/sf-skills"
license: "Apache-2.0"
stars: 1797
language: "Python"
created: "2025-11-07"
updated: "2026-12-15"
forks: 486
open_issues: 119
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 53
size_kb: 49336
archived: false
flags: ["unverified"]
risk_notes: "READMEはスキルやプラグインが頻繁に変更・改名・削除される可能性を明記。CodexでSalesforce Developmentプラグインを使うには、Codex manifestを含むリリースとCodex CLI 0.145.0以降が必要。単独スキルの利用とプラグイン全機能の対応範囲は異なる。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TiagerBao/status/2132394201627423002"]
fetched_at: "2026-12-26T18:27:43.629574+00:00"
---

# Salesforce Skills and Plugins Library

## 出来ること

- Agentforce agents、Lightning apps、Flow、Apex、SOQL、Lightning Web Components、UI bundles、オブジェクト・フィールド、権限セットなどのSalesforce開発向けスキルやプラグイン、サンプルアプリを提供する。READMEでは、スキルが実行可能なワークフロー、スクリプト、参照資料をまとめた形式と説明されている。

## 目的・背景

- Salesforce向け開発ワークフローをAgent Skillsやクライアント別プラグインとして提供するライブラリ。READMEによると、Agentforce Vibes向けに最適化され、Agent Skills対応ツールでも利用できる。

## 依存関係

- READMEにリポジトリ全体で共通する必須依存関係の一覧はない。Codex向けSalesforce Developmentプラグインは、Codex manifestを含むリリースとCodex CLI 0.145.0以降が必要と記載されている。

## 実行条件

- README記載の単独スキル導入例は `npx skills add forcedotcom/sf-skills`。Agentforce Vibesではスキルが自動インストール・更新される。プラグインの利用可能な構成要素はクライアントのmanifest対応に依存し、Claude Codeのagentsとhooksは他クライアントで自動的に利用できるとは限らない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. スキル対応クライアントで `npx skills add forcedotcom/sf-skills` を実行する。
2. Salesforce Developmentプラグインを使う場合は、READMEのクライアント別セットアップと要件を確認する。
3. 導入したスキルやプラグインを使ってSalesforce開発を進める。

## 変更履歴

- 2026-12-26: 初回登録

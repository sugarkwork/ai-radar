---
name: "Scenario for Photoshop"
genre: "coding-agent"
url: "https://github.com/scenario-labs/photoshop-plugin"
repo: "scenario-labs/photoshop-plugin"
license: "MIT"
stars: 11
language: "JavaScript"
created: "2026-10-06"
updated: "2026-12-27"
forks: 3
open_issues: 0
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 39
size_kb: 53409
archived: false
flags: ["unverified"]
risk_notes: "READMEの「verified live」は作者による確認報告であり、独立検証ではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/flxrnc/status/2131033727882973567"]
fetched_at: "2026-12-28T08:55:25.545825+00:00"
---

# Scenario for Photoshop

## 出来ること

- READMEによると、ScenarioのモデルをPhotoshop内で使い、生成、編集、アップスケール、切り抜きなどを行える。選択範囲・レイヤー・画像・生成結果に応じた操作をパネルに表示し、実行結果をレイヤーとして配置する。また、ローカルのScenario MCPサーバーを介してClaude Code、Codex、Cursor、Claude Desktopなどのエージェントから操作できる。これらはREADMEの機能説明であり、独立検証ではない。

## 目的・背景

- 画像作業中にPhotoshopを離れずScenarioの生成・編集機能を利用し、エージェントからの操作も可能にすることを目的としたプラグイン。READMEでは、操作前にScenarioクレジットの価格を表示し、エージェント操作ではクレジット消費前にパネルで承認する仕組みを説明している。

## 依存関係

- 利用にはPhotoshop 2026以降と、APIアクセス可能なScenarioアカウント（Starter以上）が必要とREADMEに記載。自分でパッケージをビルドする場合はNode.js 20以降とpnpmが必要。

## 実行条件

- READMEではPhotoshop 2026以降を要件としている。インストールにはリリースから`.ccx`パッケージを取得し、Creative Cloud経由で導入する手順が記載されている。Scenarioへのサインイン、またはScenarioプロジェクトのEditorロールを持つAPIキーとシークレットをプラグインに設定して利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから最新の`scenario-photoshop-<version>.ccx`を取得する。
2. `.ccx`をダブルクリックしてCreative Cloudの案内に従いインストールする。メニューに表示されない場合はPhotoshopを再起動する。
3. Photoshopで「Plugins > Scenario」を開き、Scenarioにサインインするか、プロジェクトのEditorロールを持つAPIキーとシークレットを設定する。
4. ドキュメントを開き、選択範囲・レイヤーなどに応じた操作を選んで実行する。

## 変更履歴

- 2026-12-28: 初回登録

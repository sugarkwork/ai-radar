---
name: "Stoa"
genre: "agent-framework"
url: "https://github.com/jarrett-del/hermes-stoa"
repo: "jarrett-del/hermes-stoa"
license: "MIT"
stars: 15
language: "JavaScript"
created: "2026-11-11"
updated: "2026-12-17"
forks: 1
open_issues: 19
commits_30d: 70
commit_cadence: "daily"
commits_90d: 100
size_kb: 52402
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・効果の実用性と再現性は未確認。READMEに対応言語の記載がないため、日本語対応は不明。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/GitTrend0x/status/2121815476053402023"]
fetched_at: "2026-12-17T10:16:34.322156+00:00"
---

# Stoa

## 出来ること

- 公式READMEでは、StoaをHermes Agent向けの軽量CRMプラグインと説明しています。チャットやSlackなどから営業パイプラインの記録・更新、候補企業の市場マップ作成、入力リストの取り込み、承認待ちの提案、Google Sheetsとの同期などを行えるとしています。これらはREADMEに記載された機能説明で、実用性や再現性は未確認です。

## 目的・背景

- READMEは、少人数の営業チーム向けに、パイプライン管理やフォローアップを普段使う場所から扱えるCRMとして紹介しています。

## 依存関係

- Hermes Agentのプラグインとして利用する手順がREADMEに記載されています。Google Sheets同期やSlack連携などの各機能に必要な個別設定・依存関係は、確認できたREADME本文の範囲では特定できません。

## 実行条件

- READMEはHermes DesktopまたはWebappでの利用に触れています。別途、Hermes Agentを使わないmacOS 14以降・Apple silicon向けの無料アプリも案内していますが、これは別アプリとして説明されています。Stoaリポジトリのプラグインについて、追加の実行条件は確認できた本文の範囲では不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`hermes plugins install jarrett-del/hermes-stoa`、`hermes plugins enable stoa`、`hermes gateway restart`を実行し、Hermes DesktopまたはWebappの「Capabilities → Plugins」で有効化します。手順の実動作は未確認です。

## 変更履歴

- 2026-12-17: 初回登録

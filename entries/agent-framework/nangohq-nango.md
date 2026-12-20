---
name: "Nango"
genre: "agent-framework"
url: "https://github.com/NangoHQ/nango"
repo: "NangoHQ/nango"
license: "unknown"
stars: 13503
language: "TypeScript"
created: "2020-04-09"
updated: "2026-12-18"
forks: 1630
open_issues: 150
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 666952
archived: false
flags: ["unverified"]
risk_notes: "READMEではセルフホスト版の機能は限定されるとされていますが、対象機能の詳細はこの資料から確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/abir35627/status/2122107163128774938"]
fetched_at: "2026-12-20T01:15:53.497264+00:00"
---

# Nango

## 出来ること

- 公式READMEによると、AIエージェント向けに1,800以上のAPIと27,000以上の事前構築済みツールを提供し、認証、APIプロキシ、TypeScript関数による連携処理を扱います。ツール呼び出しとMCP、データ同期、Webhook処理などの用途が記載されています。

## 目的・背景

- 外部APIとの認証や連携処理をまとめて扱い、AIエージェントやアプリから利用できるようにするプラットフォームとして紹介されています。READMEには本番利用実績や処理規模に関する作者側の説明もありますが、独立した実測としては確認していません。

## 依存関係

- READMEの例ではNode.js用SDK `@nangohq/node` をTypeScriptから読み込んでいます。完全な依存関係一覧はこのREADME抜粋からは確認できません。

## 実行条件

- Nango Cloud、BYOC、自前セルフホストの利用形態が案内されています。READMEはセルフホストを無料で利用できる一方、機能セットに制限があるとしています。詳しい環境要件や制限内容はこの資料から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のQuickstartでは、(1) Nangoに登録してIntegrationsタブで連携を作成、(2) Connectionsタブで接続を作成して認証フローを完了、(3) `@nangohq/node` の `Nango` クライアントをsecret keyで初期化し、`getConnection('<INTEGRATION-ID>', '<CONNECTION-ID>')` で接続情報を取得します。これは公式READMEに掲載された手順で、実機での動作確認を示すものではありません。

## 変更履歴

- 2026-12-20: 初回登録

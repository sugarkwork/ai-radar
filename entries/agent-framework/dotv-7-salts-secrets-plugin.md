---
name: "Salt's Secrets"
genre: "agent-framework"
url: "https://github.com/dotv-7/salts-secrets-plugin"
repo: "dotv-7/salts-secrets-plugin"
license: "MIT"
stars: 21
language: "Python"
created: "2026-11-08"
updated: "2026-11-11"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 26
size_kb: 1692
archived: false
flags: ["unverified"]
risk_notes: "セキュリティ上の隔離性能や実運用での再現性は独立検証していない。導入前にREADMEの制限事項と設定要件を確認すること。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/GitTrend0x/status/2121453100183523426"]
fetched_at: "2026-12-13T13:31:29.637121+00:00"
---

# Salt's Secrets

## 出来ること

- READMEによると、Hermes Agentで送信者ごとにオーナー用プロフィールと公開用プロフィールを使い分け、公開プロフィールに共有する情報やツールを設定するプラグイン。READMEは、公開側に専用のSOUL.mdと状態領域を用意し、公開対象として選んだ情報だけを投影する構成を説明している。これらはREADMEに記載された機能説明であり、独立した実機検証結果ではない。

## 目的・背景

- 個人情報や非公開の会話・記憶にアクセスできるエージェントを他者と共有する際、公開用のプロフィールを分けて共有内容を制御することを目的としてREADMEに説明されている。README中の人物・会話例は架空のデモと明記されている。

## 依存関係

- README記載の要件はHermes Agent 0.23.0以上、APIサーバー有効化、インプロセスプラグイン（plugins.isolation: in_process）。

## 実行条件

- README記載ではHermes AgentのAPIサーバーを有効にし、plugins.isolationをin_processに設定する。gateway.multiplex_profilesも無効でないことがセットアップ要件。利用者自身がオーナーを--ownerで指定し、公開プロフィールで使うモデルを別途選ぶ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `hermes plugins install salts-secrets` でインストールし、`hermes salts-secrets setup --owner telegram:123456 --owner-name "your handle"` でオーナーを設定、`hermes gateway restart` でゲートウェイを再起動し、`hermes salts-secrets check` で設定を確認する。その後、HermesダッシュボードのSalt's Secretsタブで公開する情報を選ぶ。オーナー識別子や設定値は利用環境に合わせる。

## 変更履歴

- 2026-12-13: 初回登録

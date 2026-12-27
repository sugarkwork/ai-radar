---
name: "Modulator"
genre: "coding-agent"
url: "https://github.com/PathGuided/modulator"
repo: "PathGuided/modulator"
stars: 193
forks: 14
open_issues: 2
size_kb: 17768
language: "JavaScript"
created: "2026-12-20"
updated: "2026-12-27"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2137081187612954764"]
fetched_at: "2026-12-27T17:04:58.270034+00:00"
---

# Modulator

## 出来ること

- コーディングエージェントの実行中イベントに応じてルールを適用し、編集対象の不一致からの復帰、大きなコンソール出力の退避、TypeScriptまたはElixir変更後のチェック完了ゲート、作業完了後の新しいコンテキストでのレビューなどを行う。別モデルによる追加レビューや失敗再現チェックはREADMEでオフが既定とされています。これらはREADMEに記載された機能で、独立した実機検証結果ではありません。

## 目的・背景

- READMEでは、長いセッション中にエージェントが初期指示から逸れたり、ツールエラーに対応できなかったりする問題に対し、イベント発生時に介入する仕組みとして説明されています。正常なターンではセッション途中のトークン追加がない、と作者は説明しています。

## 依存関係

- READMEによると、パッケージは公開npmレジストリではなくGitHubまたはローカルチェックアウトから導入します。Piで使う場合はPi 1.9以上が必要です。

## 実行条件

- Node.js 22.19.0以上が必要です。Pi内で実行する場合はPi 1.9以上も必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のオフラインデモは、リポジトリをcloneしてディレクトリへ移動後、`npm run demo`を実行します。Piへの導入例は`pi install git:github.com/PathGuided/modulator`、起動例は`pi --modulator-role build`です。READMEでは、デモはAPIキーやエージェントのインストールを必要とせず、ネットワークリクエストなしで複数の動作を試すと説明されています。

## 変更履歴

- 2026-12-27: 初回登録

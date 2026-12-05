---
name: "hermes-plugins"
genre: "agent-framework"
url: "https://github.com/42-evey/hermes-plugins"
repo: "42-evey/hermes-plugins"
license: "MIT"
stars: 558
language: "Python"
created: "2026-03-24"
updated: "2026-10-24"
forks: 61
open_issues: 1
commits_30d: 20
commit_cadence: "daily"
commits_90d: 21
size_kb: 417
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119487363659538818"]
fetched_at: "2026-11-22T14:07:20.547905+00:00"
---

# hermes-plugins

> 出典の確認日時: 2026-11-22 14:07 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Hermes Agent向けのプラグインとスキルを提供する。READMEでは、自律的な計画・振り返り・目標管理、委任、出力検証や安全対策、記憶・RAG、テレメトリや状態監視、GitHub・Web調査・Telegramなどとの連携が挙げられている。プラグインは設定済みのプロバイダーやモデルを通じてLLMを呼び出す。

## 目的・背景

- Hermes Agentに同梱されている機能を補うワークフロースキルと、追加プラグインを提供する。READMEによると、プラグインはHermes v0.22.5でdoctorとvalidateを通過し、スキルはローカルモデルを使う新規インストール環境で読み込めることを確認したとしている。これは配布者の報告であり、独立した実測ではない。

## 依存関係

- Hermes Agentが必要。個々の機能には追加設定が必要な場合がある。例として、evey-ragはQDRANT_URL、EMBED_BASE_URL、埋め込みサーバー用OPENAI_API_KEYを挙げ、evey-memory-consolidateはLangfuse、Qdrant、Ollamaの接続変数を挙げている。外部サービス連携や必要変数はプラグインごとに異なる。

## 実行条件

- READMEの記載では、プラグインは一つのフォルダー単位でインストールでき、--enableで有効化する。稼働中のgatewayには起動時に読み込んだコードが使われるため、更新後はgatewayの再起動が必要。スキルはパス指定でインストールするか、cloneしたフォルダーをskills.external_dirsに設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プラグインは `hermes plugins install 42-evey/hermes-plugins/evey-goals --enable`、スキルは `hermes skills install 42-evey/hermes-plugins/skills/software-development/verify-before-done` で導入する。プラグインの確認には `hermes plugins doctor --ci ./<plugin>` と `hermes plugins validate ./<plugin>` を使う。

## 変更履歴

- 2026-12-05: 初回登録

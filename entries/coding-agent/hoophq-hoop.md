---
name: "hoophq/hoop — エージェント向けランタイム制御サイドカー"
genre: "coding-agent"
url: "https://github.com/hoophq/hoop"
repo: "hoophq/hoop"
license: "MIT"
stars: 896
language: "Go"
created: "2022-08-29"
updated: "2026-12-25"
forks: 68
open_issues: 92
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 171755
archived: false
flags: ["unverified"]
risk_notes: "READMEはPII検出がパターンベースで完全ではないこと、各SQL文を個別に判定しトランザクション文脈を見ないこと、TLSがサイドカーを通過すると検査できないことを記載しています。無料プランではサイドカー1プロセスあたりガードレール1ルール・マスキング1ルールまでで、上限解除にはライセンスが必要です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131483261671207353"]
fetched_at: "2026-12-27T14:57:30.233893+00:00"
---

# hoophq/hoop — エージェント向けランタイム制御サイドカー

## 出来ること

- エージェントとデータベース/APIの間にサイドカーを置き、応答の機微情報をメモリ上でマスキングし、設定したガードレールに該当するSQLを拒否できます。リスクのある操作は人の承認待ちにできます。README記載の対応プロトコルは postgres、mysql、mssql、oracle、mongodb、clickhouse、http、grpc、spanner、ssh、mcp、ica です。WASMプラグインで独自プロトコルを追加できると説明されています。

## 目的・背景

- READMEは、エージェントがデータやコンテキストを使う際のランタイム制御を目的として挙げています。サイドカーはリクエストを変更せず応答をマスキングすると説明しています。README上の制約として、PII検出はパターンベースで完全ではなく、マスキングはテーブルへのアクセス制限の代替ではありません。また、各SQL文を個別に判定し、トランザクション文脈を考慮しません。

## 依存関係

- READMEはサイドカーにGateway、エージェント、Presidioが不要と記載しています。制御プレーンは任意です。独自プロトコルの追加にはWASMプラグインを使うと説明されています。

## 実行条件

- READMEの例では、macOSはHomebrew tap/install、Linuxは配布サイトのインストールスクリプト、KubernetesはHelm chartで導入します。設定を config.yaml に保存し、`hoop start sidecar --config config.yaml --validate` で検証、`hoop start sidecar --config config.yaml` で起動する手順です。無料プランの初回起動はWebアプリで管理者がコードを承認してログインする手順を要します。`--no-login` はライセンスが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って `config.yaml` に listener、masking rule、guardrail ruleを設定し、`hoop start sidecar --config config.yaml --validate` で設定を確認してから起動します。例では `postgres` listenerを `127.0.0.1:15432` で待ち受け、上流DBを `127.0.0.1:5432` に指定し、メールアドレスをredact、drop/delete/truncateを拒否するルールを設定しています。エージェントの接続先を `127.0.0.1:15432` にします。

## 変更履歴

- 2026-12-27: 初回登録

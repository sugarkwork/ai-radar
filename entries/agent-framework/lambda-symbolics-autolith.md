---
name: "Autolith"
genre: "agent-framework"
url: "https://github.com/lambda-symbolics/autolith"
repo: "lambda-symbolics/autolith"
license: "ISC"
stars: 1062
language: "Common Lisp"
created: "2026-07-11"
updated: "2026-12-31"
forks: 88
open_issues: 12
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 34632
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能や長期タスクへの適性は作者の説明であり、独立した実測結果はこの資料から確認できない。対応OSはREADME記載のLinux、macOS、FreeBSD、NetBSD、OpenBSD。各LLMプロバイダーの利用条件や料金はREADMEでは確認できない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/hsianghui/status/2138616093539467593"]
fetched_at: "2026-12-31T14:45:29.616522+00:00"
---

# Autolith

## 出来ること

- READMEは、Autolithを稼働中のCommon Lispイメージ内で動作するエージェントと説明している。コードと実行状態の検査・変更・拡張、変更失敗時の復旧機構、永続メモリと記号推論、Recursive Language Modelsによる大規模データ処理、複数エージェントの協調、目標・検証基準・予定継続を用いる自律的な作業、ツール・スキル・MCPサーバーによる拡張を挙げている。これらはREADMEにある作者の機能説明で、独立検証は未確認。

## 目的・背景

- READMEでは、タスクをまたいでチャンネルを再利用し、蓄積したコンテキストと状態を保ちながら長期の作業に取り組む用途を示している。

## 依存関係

- READMEはスタンドアロンの配布バイナリとNixパッケージを案内している。モデルプロバイダー認証が必要で、複数のプロバイダー向けに `autolith auth ...` コマンドを掲載。Vertex AIでは事前に `gcloud auth application-default login` を実行し、`GOOGLE_CLOUD_PROJECT` を設定するよう記載している。完全な依存関係一覧はREADME抜粋から確認できない。

## 実行条件

- README記載の対応環境はLinux（x86_64、aarch64）、macOS（x86_64、aarch64）、FreeBSD（x86_64）、NetBSD（x86_64）、OpenBSD（x86_64）。OS以外の詳細な最低要件はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順では、対応環境で `curl -fsSL https://sh.lambda-symbolics.com/autolith | sh` を実行してインストールまたは更新し、利用するプロバイダーを `autolith auth <provider>` で認証してから `autolith` を起動する。Nixを使う場合は `nix run github:lambda-symbolics/autolith`。READMEはシェルに渡す前にインストーラースクリプトを確認する案内も記載している。

## 変更履歴

- 2026-12-31: 初回登録

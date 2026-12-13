---
name: "Forge"
genre: "coding-agent"
url: "https://github.com/tailcallhq/forgecode"
repo: "tailcallhq/forgecode"
license: "Apache-2.0"
stars: 7643
language: "Rust"
created: "2024-12-08"
updated: "2026-12-13"
forks: 1449
open_issues: 41
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 20479
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明と手順は作者の記載に基づき、独立した動作検証はありません。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/RealMarvelX/status/2121488401471852564"]
fetched_at: "2026-12-13T22:26:30.852034+00:00"
---

# Forge

## 出来ること

- 公式READMEはForgeをAI機能を開発環境に統合するターミナル向けコーディングエージェントと説明しています。対話型TUIでのコード理解、機能実装支援、デバッグ支援、コードレビュー、学習支援、リファクタリング支援などを例示しています。これらはREADMEに記載された機能・利用例です。

## 目的・背景

- 開発者がターミナルからAIの支援を利用しつつ、開発環境を自分で管理することを目的としているとREADMEは説明しています。OpenAI、Anthropicなど複数プロバイダーの利用を挙げています。

## 依存関係

- READMEのQuickstartはシェルからインストール用スクリプトを実行する手順を示し、初回起動時にAIプロバイダーの認証情報を対話的に設定すると説明しています。個別のシステム依存関係は、提示されたREADME本文からは確認できません。

## 実行条件

- READMEにある最短手順は、シェルから `curl -fsSL https://forgecode.dev/cli | sh` を実行してインストールし、`forge` を起動する方法です。事前に設定する場合は `forge provider login` の後に `forge` を実行します。READMEは初回起動時の対話的なプロバイダー認証設定も案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1. `curl -fsSL https://forgecode.dev/cli | sh` を実行。2. 初回起動時の対話フローでAIプロバイダーの認証情報を設定するか、事前に `forge provider login` を実行。3. `forge` で起動。これはREADMEに掲載された手順で、独立した動作確認はありません。

## 変更履歴

- 2026-12-13: 初回登録

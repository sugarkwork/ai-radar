---
name: "Agent Development Kit (ADK) for Java"
genre: "agent-framework"
url: "https://github.com/google/adk-java"
repo: "google/adk-java"
license: "Apache-2.0"
stars: 1838
language: "Java"
created: "2025-05-05"
updated: "2026-12-26"
forks: 481
open_issues: 130
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 26506
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131981111077019740"]
fetched_at: "2026-12-27T06:16:00.589246+00:00"
---

# Agent Development Kit (ADK) for Java

## 出来ること

- Javaでエージェントの動作、ツール利用、オーケストレーションをコードとして定義できる。事前構築済みツール、独自関数、OpenAPI仕様を利用でき、複数の専門エージェントを階層的に組み合わせられる。READMEにはGoogle検索ツールを使うエージェントのJavaコード例と、テスト・評価・デバッグ・デモ用の開発UIが記載されている。

## 目的・背景

- Google Cloudのサービスと連携する高度なAIエージェントを、細かく制御しながら構築するためのJavaツールキット。READMEは、コードで定義することでデバッグ、バージョン管理、デプロイを行いやすくすると説明している。

## 依存関係

- READMEのMaven導入例では、`com.google.adk:google-adk:2.0.1`を指定する。開発UI用には`com.google.adk:google-adk-dev:2.0.1`も案内されている。

## 実行条件

- Java向けのツールキット。READMEにはMaven依存関係の追加例があるが、必要なJavaのバージョンやOSの条件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Mavenプロジェクトの依存関係に`com.google.adk:google-adk:2.0.1`を追加し、READMEの例のように`LlmAgent.builder()`でエージェント名、説明、モデル、指示、ツールを設定して`build()`する。開発UIを使う場合は`com.google.adk:google-adk-dev:2.0.1`も追加する。

## 変更履歴

- 2026-12-27: 初回登録

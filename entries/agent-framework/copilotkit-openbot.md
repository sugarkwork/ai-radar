---
name: "OpenBot"
genre: "agent-framework"
url: "https://github.com/CopilotKit/OpenBot"
repo: "CopilotKit/OpenBot"
license: "MIT"
stars: 15282
language: "TypeScript"
created: "2026-08-17"
updated: "2026-12-12"
forks: 1941
open_issues: 396
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 209933
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・対応環境・手順は記載内容として整理したもので、実用性や再現性は独立検証していない。投稿の「無料」「アプリやワークフローに合わせて調整」「AIモデルと連携を設定してタスクを自動化」という説明のうち、無料で使える範囲や具体的な設定・自動化手順は、提供されたREADME本文からは確認できない。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/RoundtableSpace/status/2121313395387605260"]
fetched_at: "2026-12-12T04:19:50.836327+00:00"
---

# OpenBot

## 出来ること

- CopilotKitのREADMEはOpenBotをセルフホスト可能なAIワークスペースと説明し、モデルの選択、組み込みBotやAG-UI経由の既存エージェント接続、MCPツールの利用を案内している。チーム向け機能として会社のサインイン、権限、承認、監査も記載されている。これらはREADMEに記載された機能説明であり、独立した動作確認ではない。

## 目的・背景

- READMEは、モデル、エージェント、ツール、実行基盤を選びながら、エージェントを一つのワークスペースで扱う構成を掲げている。個人向けにはノートPC上でフロントエンドとDockerベースのバックエンドをまとめて動かすアプリ、チーム向けには自前インフラへのKubernetesデプロイを案内している。

## 依存関係

- ノートPC向けアプリはREADME上でフロントエンドとDockerベースのバックエンドを含む自己完結型として説明されている。チーム向けのKubernetes構成ではHelmチャートを使用する旨が記載されている。ソースから実行する際の依存関係の詳細は、提供されたREADME本文では確認できない。

## 実行条件

- READMEに記載された配布対象はMac（Apple siliconおよびIntel）とWindows x64。ノートPC向けアプリはターミナルや開発者ツール不要と記載されている。チーム向けにはKubernetes上でのデプロイ方法が案内されている。各環境の詳細要件は提供されたREADME本文からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、ノートPC向けは利用環境に対応するMacまたはWindows用アプリを取得して開始する。ソースから実行する場合はREADME内の「Run from source」を参照する。Kubernetesへのチーム向けデプロイには専用のセットアップ案内がある。個別の設定値やコマンドは提供されたREADME本文の範囲では確認できない。

## 変更履歴

- 2026-12-12: 初回登録

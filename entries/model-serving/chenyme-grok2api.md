---
name: "Grok2API"
genre: "model-serving"
url: "https://github.com/chenyme/grok2api"
repo: "chenyme/grok2api"
license: "MIT"
stars: 7930
language: "Go"
created: "2025-10-10"
updated: "2026-12-12"
forks: 2333
open_issues: 7
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 57
size_kb: 12521
archived: false
flags: ["unverified"]
risk_notes: "READMEは技術調査・学習目的とし、Grokの利用規約と現地法令の遵守を求めている。Grokの公式規約との適合性や実際の動作は独立確認していない。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/RealMarvelX/status/2121488401471852564"]
fetched_at: "2026-12-13T22:26:07.450526+00:00"
---

# Grok2API

## 出来ること

- READMEによると、Grok Build・Grok Web・Grok Consoleのアカウントプールを管理し、OpenAI互換およびAnthropic互換のAPIを提供するGo製ゲートウェイ。READMEはResponses、Chat Completions、Anthropic Messages、画像、非同期動画API、アカウント管理、モデルルーティング、監査・利用量管理などを機能として挙げている。各機能はREADME上の説明であり、独立した動作検証結果ではない。

## 目的・背景

- READMEは、複数のGrokプロバイダーを統合し、認証情報・クォータ・モデル同期とリクエスト経路選択を管理するゲートウェイとして説明している。用途は技術調査・学習目的と記載されている。

## 依存関係

- READMEの冒頭はGo 1.26、React 19を示し、データベースにSQLiteまたはPostgreSQL、実行時ストレージにMemoryまたはRedisを挙げている。全機能に必要な依存関係や選択条件の詳細は、提示されたREADME抜粋からは確認できない。

## 実行条件

- README記載では公式コンテナイメージはlinux/amd64およびlinux/arm64対応。Quick startはGitとDocker等の環境要件を網羅しているか、提示されたREADME抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startにある手順：`git clone https://github.com/chenyme/grok2api.git`、`cd grok2api`、`cp config.example.yaml config.yaml`。続いて`openssl rand -hex 32`と`openssl rand -base64 32`でシークレット値を生成し、`config.yaml`の`jwtSecret`と`credentialEncrypt`に設定する。これはREADME記載の手順であり、実行・再現性は未確認。

## 変更履歴

- 2026-12-13: 初回登録

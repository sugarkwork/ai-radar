---
name: "skillsaw"
genre: "coding-agent"
url: "https://github.com/stbenjam/skillsaw"
repo: "stbenjam/skillsaw"
license: "Apache-2.0"
stars: 83
language: "Python"
created: "2026-05-07"
updated: "2026-12-29"
forks: 17
open_issues: 6
commits_30d: 37
commit_cadence: "daily"
commits_90d: 83
size_kb: 17094
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2137942218727961005"]
fetched_at: "2027-01-01T00:14:28.307350+00:00"
---

# skillsaw

## 出来ること

- skills、プラグイン、CLAUDE.md・AGENTS.mdなどの指示ファイル、hooks、MCP設定をlintする。複数のエージェント環境向けの構造検証、内容品質の検査、サプライチェーン上のリスク検出を行い、安全な修正は自動適用できる。出力形式はtext、JSON、SARIF、HTML、Code Climate。

## 目的・背景

- AIコーディングエージェントを制御するファイルの構造、内容、リポジトリ整合性、セキュリティ上の問題を検出するlintツール。READMEは複数のエージェント環境を同じプロジェクト内で検査できるとしている。

## 依存関係

- README記載の基本的な実行例ではuvxを使用し、インストール不要。MCPサーバーからAgent Skillsを取得してlintする場合は、任意のmcp extraを追加する方法も記載されている。

## 実行条件

- リポジトリ内でuvx skillsawを実行する方法がREADMEに記載されている。CIやローカル、コーディングエージェント内で利用できるとの説明もある。OSやPythonのバージョン要件は添付READMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリでuvx skillsaw treeを実行すると検出対象を表示し、uvx skillsawでlintを実行する。安全な決定的修正はuvx skillsaw fixで適用できる。

## 変更履歴

- 2027-01-01: 初回登録

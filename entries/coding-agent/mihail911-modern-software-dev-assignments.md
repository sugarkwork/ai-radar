---
name: "CS146S: The Modern Software Developer assignments"
genre: "coding-agent"
url: "https://github.com/mihail911/modern-software-dev-assignments"
repo: "mihail911/modern-software-dev-assignments"
license: "unknown"
stars: 5659
language: "Python"
created: "2025-08-07"
updated: "2026-11-23"
forks: 1179
open_issues: 3
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 7
size_kb: 1564
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は授業を2025年秋とするが、READMEはStanford Universityで2026年秋に教えられると記載している。 元投稿は授業を2025年秋と記載するが、READMEはStanford Universityで2026年秋に教えられる授業としている。課題内容の詳細は元投稿者の説明であり、ここで個々の課題や動作は確認していない。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ruyi3699/status/2122309207626047725"]
fetched_at: "2026-12-21T22:59:35.335064+00:00"
---

# CS146S: The Modern Software Developer assignments

## 出来ること

- 元投稿者は、課題がプロンプトの基礎、既存アプリへの機能追加、MCPサービス作成、Claude Codeでの自動化、Semgrepによる脆弱性の修正、複数の技術スタックでの実装などを扱うと説明している。これらの詳細は投稿者の説明であり、添付READMEでは個別の課題内容を確認できない。

## 目的・背景

- READMEによると、このリポジトリはStanford UniversityのCS146S「The Modern Software Developer」の課題置き場で、同授業は2026年秋に開講と記載されている。元投稿は2025年秋と述べており、年度が食い違う。

## 依存関係

- READMEは、Conda環境を有効化した状態でリポジトリのルートからPoetryを使って依存関係をインストールする手順を記載している。個別課題ごとの依存関係はここでは確認できない。

## 実行条件

- README記載のセットアップ手順はPython 3.12を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: Anacondaをインストールして新しいターミナルを開き、`conda create -n cs146s python=3.12 -y`、`conda activate cs146s`を実行する。続いて`curl -sSL https://install.python-poetry.org | python -`でPoetryをインストールし、リポジトリのルートで`poetry install --no-interaction`を実行する。

## 変更履歴

- 2026-12-22: 初回登録

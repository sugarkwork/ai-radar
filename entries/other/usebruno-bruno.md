---
name: "Bruno"
genre: "other"
url: "https://github.com/usebruno/bruno"
repo: "usebruno/bruno"
license: "MIT"
stars: 48988
language: "JavaScript"
created: "2022-09-27"
updated: "2026-12-24"
forks: 3290
open_issues: 2096
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 73545
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135730896804483250"]
fetched_at: "2026-12-24T05:26:16.755469+00:00"
---

# Bruno

## 出来ること

- APIを探索・テストするクライアント。APIリクエストの情報をOpenCollection YAML形式で保存し、コレクションをGitなどのバージョン管理システムで共有できる。CLIではコレクション全体、単一リクエスト、環境を指定したフォルダを実行できる。

## 目的・背景

- 公式READMEは、BrunoをPostmanなどに代表される従来のAPIクライアントに対する選択肢として紹介し、コレクションをローカルに保存する設計と、クラウド同期を追加する予定がないことを説明している。

## 依存関係

- デスクトップ版はMac、Windows、Linux向けのバイナリまたは複数のパッケージマネージャーから導入できる。CLIはnpmで `@usebruno/cli` をインストールする手順が掲載されている。Docker版CLIはホストにNode.jsやnpmをインストールせずに利用できるとREADMEに記載。

## 実行条件

- READMEに記載されたデスクトップ対応OSはMac、Windows、Linux。Docker版CLIはlinux/amd64とlinux/arm64向けのイメージを提供するとされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップ版は公式README記載のOS別パッケージマネージャーでインストールするか、公式ダウンロードページから入手する。CLIは `npm install -g @usebruno/cli` で導入し、コレクションのディレクトリで `bru run` を実行する。

## 変更履歴

- 2026-12-24: 初回登録

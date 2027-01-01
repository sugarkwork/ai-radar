---
name: "猫咖 · Clowder"
genre: "coding-agent"
url: "https://github.com/zts212653/clowder-ai"
repo: "zts212653/clowder-ai"
stars: 4618
forks: 1000
open_issues: 11
size_kb: 1881133
language: "Go"
created: "2026-03-12"
updated: "2027-01-01"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/0xGky/status/2137789460523946298"]
fetched_at: "2027-01-01T03:32:29.339291+00:00"
---

# 猫咖 · Clowder

## 出来ること

- 公式READMEによると、同じ話題に複数のローカルコードリポジトリを接続し、AI CLIを@指定して作業依頼、並列比較、相互レビューができる。統括役による作業分解、引き継ぎ、完了確認にも対応すると説明されている。プロジェクトや話題の一覧、複数エージェントの会話、コードツリー、Git変更を作業画面に表示する。構造化された確認カードと、承認待ち・呼び出し・エラーなどを表示する受信箱も備えるとされる。

READMEが挙げる内蔵CLIはClaude Code、Codex、Antigravity、Pi、Kimi Code、OpenCode、DeepSeek (DSH)、Grok、Devin、Gemini CLI。

## 目的・背景

- 複数のAIコーディング助手を使う際、各助手の作業状況や人の判断待ちを一画面で把握しやすくすることを目指す。これはREADMEおよび投稿者の説明であり、効果の独立検証はしていない。

## 依存関係

- READMEは、GoとSQLiteを使う単一バイナリで、DockerやRedisは不要と説明している。ソースから構築する場合はGoとpnpmが必要。

## 実行条件

- READMEに記載された配布対象はWindows、macOS、Linux。デスクトップクライアントはWindowsとmacOS向け、Linuxはamd64 / arm64のCLIバイナリを提供するとされる。コマンドラインの一括インストール手順はmacOS / Linux向け。Windowsデスクトップ版は管理者権限なしのポータブル版も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS / LinuxではREADME記載のコマンドでインストーラーを実行する。

```sh
curl -fsSL https://raw.githubusercontent.com/zts212653/clowder-ai/main/scripts/install.sh | sh
```

起動後は `clowder start`、状態確認は `clowder status`。Windows / macOSではGitHub Releasesから対応するインストーラーを入手する手順が案内されている。

## 変更履歴

- 2027-01-01: 初回登録

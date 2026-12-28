---
name: "Pi Subagent"
genre: "agent-framework"
url: "https://github.com/mjakl/pi-subagent"
repo: "mjakl/pi-subagent"
license: "MIT"
stars: 85
language: "JavaScript"
created: "2026-02-14"
updated: "2026-12-14"
forks: 23
open_issues: 3
commits_30d: 30
commit_cadence: "daily"
commits_90d: 42
size_kb: 625
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとPi 1.x（1.0以降）が必要。READMEにはPi 0.x向けの案内もありますが、提供された抜粋が途中で終わっているため、その対応範囲や手順は確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130558279302496634"]
fetched_at: "2026-12-28T21:27:42.574796+00:00"
---

# Pi Subagent

## 出来ること

- エージェントを別々のヘッドレスPiプロセスで実行し、調査やレビューの要約をメインの会話に返す。1回の呼び出しで1〜8件を割り当て、最大4件を同時実行できるとREADMEに記載。エージェントごとにモデル、thinking、toolsまたはnoTools、作業ディレクトリ、タイムアウトを設定できる。名前付きセッションを指定すると、後続の呼び出しでそのエージェントの履歴を継続できる。

## 目的・背景

- 専門エージェントに調査やレビューを分担させ、検索履歴などをメインの会話から分離して結果の要約を受け取るためのPi拡張。エージェント定義はMarkdownファイルまたはフォルダー内のagent.mdで記述する。

## 依存関係

- READMEではPi 1.x（1.0以降）を要求。npmまたはGit経由のPi installを案内している。手動導入では拡張ディレクトリへのclone後にnpm installを実行する手順が記載されている。

## 実行条件

- README記載の導入例は `pi install npm:@mjakl/pi-subagent`。エージェント定義はユーザー、信頼済みプロジェクト、または選択されたフォルダーエージェントのローカルなagentsディレクトリに配置できる。プロジェクト定義には明示的な信頼設定が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pi 1.x環境で `pi install npm:@mjakl/pi-subagent` を実行する。READMEの例にならい `~/.pi/agent/agents/review.md` などにfrontmatter付きのMarkdown定義を作成し、Piに担当内容を依頼する。

## 変更履歴

- 2026-12-28: 初回登録

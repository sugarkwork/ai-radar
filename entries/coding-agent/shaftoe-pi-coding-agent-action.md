---
name: "Pi Coding Agent Action"
genre: "coding-agent"
url: "https://github.com/shaftoe/pi-coding-agent-action"
repo: "shaftoe/pi-coding-agent-action"
license: "MIT"
stars: 83
language: "TypeScript"
created: "2026-03-21"
updated: "2026-12-20"
forks: 27
open_issues: 6
commits_30d: 31
commit_cadence: "daily"
commits_90d: 100
size_kb: 233727
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134906930493624721"]
fetched_at: "2026-12-21T16:51:43.261912+00:00"
---

# Pi Coding Agent Action

## 出来ること

- Pi coding agentをGitHub、Codeberg、セルフホストのForgejoなど、GitHub互換APIとCI/CD環境変数を提供するプラットフォームのワークフローに組み込める。IssueやPRへのコメントを契機にした支援、自動レビュー、定期メンテナンス、セッション共有などをREADMEで用途として挙げている。

## 目的・背景

- PiをCLIとして実行する際のskills、extensions、AGENTS.md、セッション共有などをCI/CDワークフローで扱い、Issue/PR連携や複数セッション・アクションの連結に使うためのGitHub Action。

## 依存関係

- README記載のビルドにはPi SDK（@earendil-works/pi-coding-agent）v1.10.0などが含まれる。実行時はesbuildで単一のdist/index.jsにバンドルされ、node_modulesは不要。HTMLテンプレートとテーマJSONはdist/pi-sdk/にコピーされる。

## 実行条件

- GitHub、Codeberg、セルフホストForgejoなど、GitHub互換APIとCI/CD環境変数を提供するプラットフォームが対象。ワークフローの権限に応じて起動者を制限すること、forkからのPRレビューを無効化することをREADMEは推奨している。プロジェクト信頼は自動的に有効化され、チェックアウト内のAGENTS.md、.pi設定、extensions、skillsが読み込まれ得る。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `.github/workflows/pi-agent.yml`などのワークフローファイルを作成する。安定版を使う場合は、README例のように`uses: shaftoe/pi-coding-agent-action@v2.32.0`とバージョンを固定する。

## 変更履歴

- 2026-12-22: 初回登録

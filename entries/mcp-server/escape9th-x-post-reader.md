---
name: "x-post-reader"
genre: "mcp-server"
url: "https://github.com/escape9th/x-post-reader"
repo: "escape9th/x-post-reader"
license: "MIT"
stars: 179
language: "Python"
created: "2026-10-09"
updated: "2026-10-18"
forks: 17
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 31
archived: false
flags: ["unverified"]
risk_notes: "公開ミラーAPIの可用性・取得結果、記載された機能や制限の実用性は独立確認していない。READMEの説明は作者の記述として扱う。日本語対応はREADMEから確認できない。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/lbang_2580/status/2129533063910805675"]
fetched_at: "2026-12-06T11:39:49.817023+00:00"
---

# x-post-reader

## 出来ること

- 公式READMEによると、公開X投稿の本文（長文を含む）、メディア、閲覧数、返信、スレッド、ユーザーの最近の投稿、メディア付き投稿、プロフィール、フォロワー・フォロー、トレンド、投稿・ユーザー検索、複数URLの一括読み取りに対応する。Agent Skill、MCP server、CLIとして利用する構成が記載されている。READMEは「全部無料、無key、無ログイン」と説明しているが、実際の利用可否やAPIの状態は独立確認していない。

## 目的・背景

- READMEは、x.comを直接取得するとログインを求めるJavaScriptの空ページになるため、公開ミラーAPI（FxEmbed / fxtwitter）経由で投稿データを取得し、MarkdownまたはJSONに整形する仕組みだと説明している。これはREADMEに記された作者の説明であり、独立した検証結果ではない。

## 依存関係

- CLIはPython 3標準ライブラリのみで動作し、READMEでは依存なしと説明されている。MCP serverとして使う場合は `pip install "mcp<2"` が記載されている。

## 実行条件

- README記載の前提はPython 3。公開内容の読み取り専用で、投稿・いいね・フォローやDM、非公開コンテンツには対応しないと説明されている。ミラーAPIは無料だがレート制限があり、約1000回/分とREADMEに記載。検索は浅い索引で空結果や404があり得るとも説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/escape9th/x-post-reader`。CLIで投稿を読む例は `python scripts/xpost.py tweet https://x.com/<投稿者>/status/<投稿ID>`。返信取得例は `python scripts/xpost.py replies <投稿ID> --count 5`。Agent Skillとして使う場合は、Claude Codeでは `cp -r x-post-reader ~/.claude/skills/`、Codexでは `cp -r x-post-reader ~/.agents/skills/`。MCP serverとして使う場合は `pip install "mcp<2"` の後、README例のように `mcp/server.py` をMCPクライアント設定に登録する。これらはREADME掲載の手順で、実行・再現性は未確認。

## 変更履歴

- 2026-12-06: 初回登録

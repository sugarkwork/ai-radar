---
name: "日本語でおｋ（claude-code-japanese-guard）"
genre: "coding-agent"
url: "https://github.com/minorun365/claude-code-japanese-guard"
repo: "minorun365/claude-code-japanese-guard"
license: "Apache-2.0"
stars: 320
language: "Python"
created: "2026-09-25"
updated: "2026-12-23"
forks: 8
open_issues: 3
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 12
size_kb: 46
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/tetumemo/status/2125164686610169986"]
fetched_at: "2026-12-28T00:42:16.644237+00:00"
---

# 日本語でおｋ（claude-code-japanese-guard）

## 出来ること

- Claude Codeのターン終了時に本文中の英字と日本語の文字数を数え、英字が日本語の3倍を超える場合に日本語での書き直しを促すStop hook。最終回答、条件に合う途中報告、デスクトップアプリのwrap_upツールが表示する「次の一手」の欄を検査する。差し戻しは1ターンに1回まで。コード、URL、Markdownリンクなどは判定対象から除外する。

## 目的・背景

- READMEの作者は、Claude Codeが長い作業のあとや英語のツール出力を読んだあとに英語で返答することがあり、CLAUDE.mdに日本語で応答するよう記載しても防げなかったため、ターン末尾で本文を検査するhookを作ったと説明している。

## 依存関係

- READMEにはPython 3のみで動作し、追加パッケージは不要と記載されている。

## 実行条件

- Claude Codeのhookとして設定する。StopとPreToolUseに設定を追加し、PreToolUseではmcp__.*__wrap_up matcherを使う。設定後、新しく開いたセッションから有効になる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順では、hookスクリプトを~/.claude/hooks/japanese-guard.pyへ配置して実行権限を付け、~/.claude/settings.jsonのhooks.Stopとhooks.PreToolUseに指定の設定を追加する。その後、設定JSONの読み込みとhookの実行を確認する。READMEにはcurlでスクリプトを取得するコマンドも掲載されている。

## 変更履歴

- 2026-12-28: 初回登録

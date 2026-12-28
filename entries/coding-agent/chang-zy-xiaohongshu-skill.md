---
name: "小红书 Skill for Codex"
genre: "coding-agent"
url: "https://github.com/chang-zy/xiaohongshu-skill"
repo: "chang-zy/xiaohongshu-skill"
license: "MIT"
language: "Python"
created: "2026-08-23"
updated: "2026-10-04"
archived: true
open_issues: 0
commit_cadence: "stale"
size_kb: 338
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿紹介はClaude Code向けの導入コマンドを示すが、対象リポジトリのREADMEはCodexを主な利用環境として説明し、具体的な導入手順もCodex向け。READMEは他Agentとの互換性に触れるものの、Claude Codeでの導入手順を確認できない。 投稿の紹介はClaude Code向けだが、READMEはCodexを主な利用環境として説明し、他の互換Agentについては具体的な導入手順を示していない。Windows対応はREADMEで確認できない。READMEの一例では検索・詳細取得・画像取得・投稿画面入力を検証したと作者が記載する一方、公開ボタンの操作はその検証に含まれない。独立した実機検証ではない。"
stars: 8
forks: 3
commits_30d: 0
commits_90d: 1
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/LuckyVerse7/status/2130658950190346452"]
fetched_at: "2026-12-28T13:18:29.751115+00:00"
---

# 小红书 Skill for Codex

## 出来ること

- READMEによると、Codexから小紅書の投稿検索、本文・画像・コメントの閲覧、アカウント調査、投稿内容の準備、画像・動画・長文の投稿画面入力、明示的な確認後の公開または下書き保存を行うブラウザー自動化Skill。日常的な「いいね」「收藏」、指定したコメントや返信の送信も記載されている。作者は、伝播効果を保証せず、アカウントの露出・転換データも提供しないと説明している。

## 目的・背景

- 小紅書の調査、コメント確認、投稿準備をCodexとの対話に組み込むことを目的とする。READMEはCodexを主な利用環境とし、標準的なSKILL.md構造により他の互換Agentも接続可能と説明している。

## 依存関係

- README記載の必要環境はPython 3.11以上、uv、Google Chrome。Chrome拡張「XHS Bridge」をリポジトリのextension/から読み込み、有効化して使用する。

## 実行条件

- READMEの手順では、リポジトリをCodexのユーザーまたはプロジェクト用Skillディレクトリに配置し、uv syncを実行してChrome拡張を読み込む。ログイン確認はuv run python scripts/cli.py check-loginで行い、未ログインの場合はCodexからログインを開始する。Chromeが実行可能で、拡張が有効であることが必要。Windows対応はREADMEで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCodex向け手順：1) Python 3.11以上、uv、Chromeを用意する。2) リポジトリを~/.agents/skills/xiaohongshu-skillsなどにcloneし、リポジトリ内でuv syncを実行する。3) Chromeのchrome://extensions/で開発者モードを有効にし、リポジトリのextension/を読み込む。4) uv run python scripts/cli.py check-loginでログイン状態を確認する。5) Codexに検索・閲覧などの依頼をする。公開操作は内容を確認してから実行するようREADMEに記載されている。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "The YouTube agent skill"
genre: "agent-framework"
url: "https://github.com/Jakeschincariol/youtube-agent-skill"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はGrok Botと6エージェントを説明するが、対象READMEはClaude向け11スキルと説明している。 元投稿のGrok Botと6エージェントという説明は、READMEのClaude向け11スキルという説明と一致しない。投稿の制作件数や実績は対象リポジトリの実績として確認できない。READMEによれば自動公開機能はない。"
repo: "Jakeschincariol/youtube-agent-skill"
stars: 10868
forks: 2857
open_issues: 175
size_kb: 32
language: "Python"
created: "2026-09-16"
updated: "2026-09-16"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fleyta88/status/2121913071278973254"]
fetched_at: "2026-12-21T11:06:54.265248+00:00"
---

# The YouTube agent skill

## 出来ること

- READMEでは、台本とフックの作成、タイトルとサムネイルの組み合わせ点検、字幕からの編集指示作成、コメント整理、週間計画、競合動画分析、視聴維持率分析、Shorts候補抽出、SEO、チャプター作成、チャンネル監査の11スキルを説明している。公開は利用者が行う。

## 目的・背景

- YouTube制作の各工程をClaudeのスキルとして再利用する。著者によれば、フック採点はヒューリスティックであり、再生数の予測には使えない。

## 依存関係

- READMEによれば付属のPythonツール6本はPython 3で動作し、追加依存はない。Claude Codeを使わずチャットにSKILL.mdを貼る方法ではPythonツールを利用できない。

## 実行条件

- Claude Codeのグローバルまたはプロジェクト内スキルとして導入可能。READMEは無料、MIT、登録・APIキー不要と説明する。OSの対応範囲はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、リポジトリをcloneし、skills/yt-*を ~/.claude/skills/ にコピーする。Claudeで /yt-script を確認する。必要に応じて templates/voice.md を ~/.claude/youtube/voice.md にコピーして記入する。

## 変更履歴

- 2026-12-22: 初回登録

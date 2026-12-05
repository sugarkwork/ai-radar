---
name: "Muse Video Prompt Skill"
genre: "prompt-design"
url: "https://github.com/masonmosen/muse-video-prompt-skill"
repo: "masonmosen/muse-video-prompt-skill"
license: "MIT"
stars: 152
language: "Python"
created: "2026-10-05"
updated: "2026-11-05"
forks: 33
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 7
size_kb: 28
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、Muse内蔵動画生成は2026-11-05時点で地域制限による403（video_not_available）が続いており、解除まで新しいデモ動画を生成できない。これはREADMEの記述であり、現在の状態は独立確認していない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/HeLi8866/status/2124472939877961921"]
fetched_at: "2026-11-23T17:20:58.472912+00:00"
---

# Muse Video Prompt Skill

> 出典の確認日時: 2026-11-23 17:20 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Muse内蔵動画生成向けのプロンプト作成から、複数クリップの接続、抽出フレームによる確認までのワークフローをまとめたAgent Skill。READMEは、尺・画角、人物、場面、時間ごとの動き、カメラ、音声・台詞、制約を含む六段式テンプレートと、POV、トーキングヘッド、多段構成の変種を説明している。複数クリップはsnapshot IDでつなぎ、ffmpegで連結する手順を案内。各生成後のフレーム抽出と、プロンプトに沿った点・ずれた点の記録も含む。

## 目的・背景

- READMEは、短いAI動画制作ではプロンプトの具体化、長尺化した際の一貫性、人物の一貫性が課題だとし、内蔵動画生成の実作業を短い反復で進めるワークフローとして本Skillを位置づける。顔の一貫性や参照画像の再現は保証されないと明記している。

## 依存関係

- READMEに記載された連結手順ではffmpegを使う。追加の依存関係はREADMEから確認できない。

## 実行条件

- Agent Skills形式のファイルをエージェントのskillsディレクトリへ配置して利用する。例としてClaude Codeの `~/.claude/skills/muse-video-prompt-skill/` が示されている。READMEはMuse内蔵動画生成の利用が地域制限で403になる場合があると記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、エージェントのskillsディレクトリへ配置すること。例: `git clone https://github.com/masonmosen/muse-video-prompt-skill.git`。その後、SKILL.mdを入口としてワークフローを参照する。

## 変更履歴

- 2026-12-05: 初回登録

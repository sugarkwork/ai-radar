---
name: "ai-video-prompting"
genre: "prompt-design"
url: "https://github.com/raphaelbgr/ai-video-prompting"
repo: "raphaelbgr/ai-video-prompting"
license: "MIT"
stars: 9
language: "Python"
created: "2026-08-27"
updated: "2026-09-03"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 154
archived: false
flags: ["unverified"]
risk_notes: "投稿はGoogle Flow向けの8つのオープンソースSkillsとして紹介しているが、READMEはGoogle Flow専用ではなく、Veo 3.1、Gemini Omni Flash、Seedance、Wan 3.0も対象に含む。投稿記載の各Skill説明とREADMEの説明が完全に一致するかは、添付されたREADMEだけでは確認できない。README中の効果・モデル挙動の記述はリポジトリ作者による説明で、独立検証済みとは確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/JamesDa55049936/status/2136477083102826521"]
fetched_at: "2026-12-26T12:01:22.208853+00:00"
---

# ai-video-prompting

## 出来ること

- READMEでは、Veo 3.1、Gemini Omni Flash（Google Flow）、Seedance、Wan 3.0向けのプロンプト作成Skill、複数クリップの連続性確認、撮影設計、短尺動画の脚本設計、音声・台詞設計、プロンプト検査用スクリプトなどを案内している。作者は、各クリップのプロンプトを自己完結させること、1クリップあたりのカメラ移動を1つにすること、複雑な動作を抑えることなどを制作上の指針として記載している。これらのモデル挙動や効果はREADME作者の説明であり、独立した実機検証結果としては確認していない。

## 目的・背景

- 作者は、短尺動画制作でのモデル挙動、失敗要因、コンテンツフィルター、費用計算、クリップ間の連続性に関する運用知識をまとめたものと説明している。SkillsはClaude Code向けの形式だが、Markdown文書として人が読む用途にも使えるとREADMEに記載されている。

## 依存関係

- READMEで確認できる範囲では、Skills自体はMarkdown文書。プロンプト検査スクリプトについてはPython標準ライブラリのみと記載されている。

## 実行条件

- Claude Codeで使う場合は、Skillディレクトリをプロジェクトの `.claude/skills/` またはユーザー領域の `~/.claude/skills/` にコピーする手順が示されている。Claude Codeを使わない場合はMarkdownを読み、関連Skillをアシスタントへのコンテキストとして貼り付ける利用方法が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneし、`skills/*` を `~/.claude/skills/` にコピーする。レビュー用に `agents` をプロジェクトの `.claude/agents` へシンボリックリンクする例もある。

## 変更履歴

- 2026-12-26: 初回登録

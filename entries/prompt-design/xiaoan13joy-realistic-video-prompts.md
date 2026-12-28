---
name: "realistic-video-prompts"
genre: "prompt-design"
url: "https://github.com/xiaoan13joy/realistic-video-prompts"
repo: "xiaoan13joy/realistic-video-prompts"
license: "MIT"
stars: 7
language: "unknown"
created: "2026-08-21"
updated: "2026-10-22"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 37
archived: false
flags: ["unverified"]
risk_notes: "READMEは効果を説明していますが、記載された効果は独立に検証されていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/beautysheep1/status/2137412728998519048"]
fetched_at: "2026-12-28T08:18:56.359311+00:00"
---

# realistic-video-prompts

## 出来ること

- 参照画像に写る人物や環境の説明を繰り返さず、動作、表情、構図、カメラ移動、現場音を含む動画生成プロンプトを設計する。READMEではSeedance 2.0、Kling、MiniMax Hailuo、MiniMax H3向けの書式や注意点を案内し、出力言語はユーザーに合わせるとしている。効果の説明はリポジトリ作者によるもので、独立検証は未確認。

## 目的・背景

- 参照画像を使った動画生成で、顔や衣装など画像内の情報をテキストで重ねて記述せず、カメラと観察可能な動作を具体化するためのプロンプトスキル。

## 依存関係

- READMEに外部ライブラリ等の依存関係の記載はない。ClaudeまたはGPT上で利用する形式として説明されている。

## 実行条件

- Claude Codeではリポジトリを`~/.claude/skills/realistic-video-prompts`へcloneしてセッションを再起動する。Claude.aiではZIPをSkillsにアップロードする。ChatGPTでは`SKILL.md`をInstructionsへ貼り付け、必要に応じて参照ファイルをKnowledgeへ追加する。

対応言語: 生成するプロンプトの言語はユーザーの入力に合わせるとREADMEに記載。特定の言語一覧や各動画モデル側の対応言語は記載なし。（出典: https://github.com/xiaoan13joy/realistic-video-prompts）
日本語対応: READMEの例と記載は中国語だが、生成プロンプトの言語はユーザーに合わせるとしている。日本語での具体的な対応範囲や動画モデル側の言語対応は未確認。（出典: https://github.com/xiaoan13joy/realistic-video-prompts）

## 最短手順

- Claude Codeでは`git clone https://github.com/xiaoan13joy/realistic-video-prompts.git ~/.claude/skills/realistic-video-prompts`を実行してセッションを再起動する。Claude.aiまたはChatGPTでの導入手順もREADMEに記載されている。

## 変更履歴

- 2026-12-28: 初回登録

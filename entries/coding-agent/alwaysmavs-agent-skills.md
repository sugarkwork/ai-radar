---
name: "Agent Skills"
genre: "coding-agent"
url: "https://github.com/alwaysmavs/agent-skills"
flags: ["unverified"]
risk_notes: "動画字幕スキルの言語対応範囲や日本語対応の詳細は、提示されたルートREADMEだけでは確認できない。"
repo: "alwaysmavs/agent-skills"
stars: 17
forks: 2
open_issues: 0
size_kb: 113343
language: "HTML"
created: "2026-07-10"
updated: "2026-07-13"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Lucy_love_AI/status/2119255842981920856"]
fetched_at: "2026-11-22T15:16:32.822331+00:00"
---

# Agent Skills

> 出典の確認日時: 2026-11-22 15:16 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 画像生成、動画字幕の作成、ブラウザーで開ける単一HTMLプレゼンテーションなどのAgent Skillsを提供する。動画字幕スキルは音声認識、字幕生成・翻訳、字幕のレイアウト調整、字幕ファイルや字幕付き動画への書き出しを案内している。

## 目的・背景

- 実務ワークフロー向けの再利用可能なAgent Skills集。各スキルは独立したディレクトリで提供され、Agent Skills形式のSKILL.mdを中心に構成される。

## 依存関係

- 動画字幕スキルにはNode.js 18以降、FFmpeg、oo CLI、Fusion ASR、OO LLMアクセスが必要。画像生成スキルはネイティブ画像ツール、またはgpt-image-2を利用するoo CLI構成を案内している。HTMLプレゼンテーションスキルは現行ブラウザーで利用でき、任意のvalidatorにNode.js 18以降を使う。

## 実行条件

- スキルのディレクトリをエージェントが認識するskillsディレクトリへコピーまたはシンボリックリンクして利用する。READMEでは、リポジトリ内の.agents/skills/または個人用の~/.agents/skills/を例示している。動画字幕スキルでは認証済みoo CLIとFusion ASR、OO LLMへのアクセスも必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するスキルのディレクトリをエージェントのskillsディレクトリへ配置し、そのスキルのSKILL.mdとREADMEに従う。動画字幕スキルでは、利用前にNode.js 18以降、FFmpeg/FFprobe、認証済みoo CLIと必要なサービスアクセスを確認する。

## 変更履歴

- 2026-12-05: 初回登録

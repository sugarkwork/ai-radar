---
name: "AI Clipping Skill for Claude Code"
genre: "coding-agent"
url: "https://github.com/social-media-skills/ai-clipping-skill"
repo: "social-media-skills/ai-clipping-skill"
license: "MIT"
stars: 56
language: "Python"
created: "2026-11-15"
updated: "2026-11-15"
forks: 9
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 6885
archived: false
flags: ["unverified"]
risk_notes: "READMEはキャンペーンの収益見積もりや投稿機能を説明していますが、収益や実際の投稿成功率は独立確認していません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AIExplorerTim/status/2125380196807356686"]
fetched_at: "2026-12-28T09:51:25.840981+00:00"
---

# AI Clipping Skill for Claude Code

## 出来ること

- 公式READMEによると、キャンペーンのbrief、提供された映像、アカウント情報を受け取り、確認用チェックリスト、アカウントごとの縦型クリップ、字幕・キャプション、投稿前チェック、投稿計画ページを作成します。接続済みアカウントへの投稿は利用者の確認後に行い、投稿リンクと提出期限を記録すると説明されています。TikTok、Instagram Reels、YouTube Shorts向けの設定やチェックにも触れています。

## 目的・背景

- READMEは、WhopおよびContent Rewardsのキャンペーン向けに、briefの条件確認や広告表示、投稿記録などを含むクリッピング作業を支援するツールとして説明しています。キャンペーンの収益や投稿結果の有効性は独立確認していません。

## 依存関係

- README記載の依存関係はPython 3.9以降、ffmpeg、クリップ作成用のPillowです。文字起こしには faster-whisper、利用者自身のGroqまたはOpenAI APIキー、またはキャンペーン提供の字幕のいずれかを使うと記載されています。

## 実行条件

- READMEでは、コマンドを実行できるエージェント（Claude Code、Codex、Cursor、OpenClawなど）を要件として挙げています。Windowsではタイムゾーン別の期限計算に `tzdata` のインストールが必要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のClaude Code向け導入コマンドは `npx skills add social-media-skills/ai-clipping-skill -g -a claude-code -y` です。導入後、エージェントにキャンペーンbrief、提供映像、アカウント情報を渡し、生成された計画を確認してから投稿する流れが説明されています。

## 変更履歴

- 2026-12-28: 初回登録

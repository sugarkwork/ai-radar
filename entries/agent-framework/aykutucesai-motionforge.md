---
name: "MotionForge"
genre: "agent-framework"
url: "https://github.com/aykutucesai/motionforge"
repo: "aykutucesai/motionforge"
license: "MIT"
language: "HTML"
created: "2026-11-02"
updated: "2026-11-03"
forks: 46
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 99166
archived: false
stars: 312
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/AKhomssi/status/2132710745959989609"]
fetched_at: "2026-12-16T01:35:58.248481+00:00"
---

# MotionForge

## 出来ること

- 公式READMEは、コーディングエージェントが依頼文から台本、音声タイミング、2D/3Dシーン、レンダリング、品質確認まで進め、MP4やカバー画像、字幕などを出力するワークフローを説明しています。これらはREADME上の作者の説明です。

## 目的・背景

- READMEは、コードでモーションデザイン動画を制作するためのツールとして紹介し、Claude Code、Codex、Cursorなどのエージェントを対象にしています。

## 依存関係

- README記載の基本要件はNode.js 18以降（22推奨）、ffmpeg、Python 3.10以降、numpyです。faster-whisper、rembg、fonttools、mediapipe、fal-client、Playwright Chromiumは任意依存として記載されています。

## 実行条件

- Codex、Cursorなどでは公式リポジトリをcloneし、AGENTS.mdをエージェントに参照させる手順が記載されています。READMEによると、各スキルはMarkdownで、シェルを実行できるエージェントが利用できます。

対応言語: READMEは台本・フック生成について10言語と記載していますが、言語一覧や各機能別の対応範囲はこの資料では確認できません。（出典: https://github.com/aykutucesai/motionforge）
日本語対応: READMEには日本語版READMEへのリンクがあります。台本生成などの機能が日本語に対応するかは、この記載だけでは確認できません。（出典: https://github.com/aykutucesai/motionforge）

## 最短手順

- Codex、Cursorなどの場合、`git clone https://github.com/aykutucesai/motionforge`を実行し、エージェントにリポジトリ内の`AGENTS.md`を参照させます。Claude Code向けには、`/plugin marketplace add aykutucesai/motionforge`、続けて`/plugin install motionforge@motionforge`とする手順がREADMEにあります。

## 変更履歴

- 2026-12-16: 初回登録

---
name: "Take One"
genre: "video-gen"
url: "https://github.com/talsiach/take-one"
repo: "talsiach/take-one"
license: "MIT"
stars: 584
language: "HTML"
created: "2026-10-13"
updated: "2026-12-12"
forks: 81
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 24
size_kb: 7085
archived: false
flags: ["unverified"]
risk_notes: "README記載の制作機能・品質評価・実績は作者による説明で、独立した動作確認ではない。一部の画像・動画・音声機能は外部サービスとアカウント、利用クレジットに依存する。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Y0urDumble/status/2136159544203939858"]
fetched_at: "2026-12-24T21:29:48.390900+00:00"
---

# Take One

## 出来ること

- READMEによると、Claude Codeから短い指示を受け、企画、台本、絵コンテ、映像、音声、編集を含む短編動画の制作を進めるスキル。コードのみでの制作に加え、利用者が承認した場合に画像・動画モデルや音声サービスを使う選択肢がある。作者はMP4出力やレビュー工程などを説明しているが、これらはREADME上の説明であり独立検証済みではない。

## 目的・背景

- 一行の指示から動画制作を進めるClaude Code用スキルとして公開されている。READMEでは、無料のコード主体の方法と、任意の有料外部サービスを組み合わせる方法を案内している。

## 依存関係

- README記載の必須要件はClaude Code、Node.js 18以降、Google Chrome、ffmpeg。画像・動画・音声の一部機能には、利用者が選択する外部サービスのアカウントやクレジットが必要になる場合がある。

## 実行条件

- README記載の導入方法は、Claude Codeからインストールを依頼する方法、または `npx skills add talsiach/take-one -g -a claude-code` を実行してから `bash ~/.claude/skills/take-one/scripts/doctor.sh` を実行する方法。作者はmacOSで開発・使用し、Git Bashを使ったWindows 11でのエンドツーエンド実行も報告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従いClaude Codeへスキルを導入し、doctor.shで不足要件を確認する。新しいClaude Codeセッションで `/take-one a 30 second launch video for <your product>` の形式で依頼し、提示される制作案と費用を確認して進め方を選ぶ。外部サービスを使う場合はREADME上、利用前に費用確認と承認を行う。

## 変更履歴

- 2026-12-24: 初回登録

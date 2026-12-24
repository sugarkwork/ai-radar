---
name: "BuildAtScale Claude Code Plugins"
genre: "coding-agent"
url: "https://github.com/buildatscale-tv/claude-code-plugins"
repo: "buildatscale-tv/claude-code-plugins"
license: "unknown"
stars: 141
language: "Python"
created: "2025-10-13"
updated: "2026-12-16"
forks: 25
open_issues: 2
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 12013
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub API上で不明。README記載の「royalty-free」音楽の個別利用条件や、動画作成の品質・再現性はここでは確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/X1Kafadzhy/status/2123137414768042128"]
fetched_at: "2026-12-24T11:13:57.694020+00:00"
---

# BuildAtScale Claude Code Plugins

## 出来ること

- BuildAtScaleのClaude Code向けプラグイン集。READMEでは、git作業向けのスラッシュコマンドやフック、Geminiモデルで画像を生成・編集するスキル、Remotionを使ってAI音声と背景音楽付きのプロモーション動画を作るpromo-videoスキルを案内している。promo-videoは製品分析、テーマ選択、Remotionの構築、音声生成、音楽付きの最終レンダリングという5段階のワークフローを説明している。

## 目的・背景

- Claude Codeの生産性向上を目的とするプラグイン集。READMEはpromo-videoをプロモーション動画制作向けとして紹介している。

## 依存関係

- promo-videoのREADME記載の前提条件はNode.js 18以上、Python 3.x、ffmpeg、ElevenLabs APIキー、Remotionのベストプラクティススキル。Whisperは音声タイミング確認用として任意だが推奨されている。

## 実行条件

- Claude Codeでマーケットプレイスを追加し、`/plugin install promo-video@buildatscale-claude-code`で導入する。READMEはスキルを`/promo-video`で呼び出すとしている。動画仕様として1920×1080を記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで`/plugin marketplace add https://github.com/buildatscale-tv/claude-code-plugins`を実行し、続けて`/plugin install promo-video@buildatscale-claude-code`で導入する。前提ソフトと`ELEVEN_LABS_API_KEY`を用意し、`/promo-video`を呼び出す。

## 変更履歴

- 2026-12-24: 初回登録

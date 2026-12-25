---
name: "CutVoke"
genre: "mcp-server"
url: "https://github.com/frankShan001/CutVoke"
flags: ["unverified"]
risk_notes: "元投稿の「画質150%向上」「5万ドル超の制作水準」「ほぼリアルタイム生成」はREADMEで確認できないため掲載しない。v0.3.6のmacOS配布物は未公証。字幕の書き出しや再生操作に既知の問題があり、外部AIサービスには別途費用やアカウントが必要な場合がある。"
repo: "frankShan001/CutVoke"
stars: 77
forks: 10
open_issues: 25
size_kb: 231337
language: "Python"
created: "2026-09-15"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/genneelcool/status/2133697723006071072"]
fetched_at: "2026-12-25T04:04:02.589289+00:00"
---

# CutVoke

## 出来ること

- MCPクライアントからカット、字幕、エフェクトを操作し、同じ非破壊のマルチトラックタイムラインをデスクトップアプリで編集できると作者は説明している。字幕の分割・装飾や、パラメーター付きトランジションの適用にも対応するとされる。

## 目的・背景

- AIによる粗編集を人間がフレーム単位で修正できるようにするローカル優先の動画編集環境。READMEではAIエージェントと手動編集がタイムラインを共有する設計を説明している。

## 依存関係

- 動画処理にはFFmpegを使用。エージェント連携にはMCPクライアントを使用する。READMEはClaude Code、Codex、Cursor、Claude Desktopを例示している。配布アプリの連携設定には同梱エンジンが指定され、Pythonの別途インストールは不要とされる。

## 実行条件

- Windows、macOS、Linux向け。ソースのPython要件は3.10以上。README記載の配布版はWindows/Linux x64がv0.3.7 Preview 1、macOSがv0.3.6 Preview。配布版とmainではプロジェクト形式などに差がある。ローカル編集にアカウントは不要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対象OSの配布アプリを取得して一度起動する。2. CutVokeのデータフォルダーにあるprofile/mcp-config.jsonを開く。3. cutvokeの設定を利用するMCPクライアントに追加する。4. 長い無音区間の検出とカット案の表示、字幕追加、9:16版の作成を依頼し、書き出し前にフレームを確認する。

## 変更履歴

- 2026-12-25: 初回登録

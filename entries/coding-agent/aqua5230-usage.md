---
name: "usage"
genre: "coding-agent"
url: "https://github.com/aqua5230/usage"
repo: "aqua5230/usage"
license: "AGPL-3.0"
stars: 408
language: "Python"
created: "2026-05-17"
updated: "2027-01-01"
forks: 79
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 242722
archived: false
flags: ["unverified"]
risk_notes: "利用枠の値や更新タイミングの正確さ、投稿にある「リアルタイム監視」の具体的な挙動は独立検証していない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138892988046873027"]
fetched_at: "2027-01-01T12:12:40.814653+00:00"
---

# usage

## 出来ること

- Claude Code、Codex、Antigravity、Grok CLI、Muse Codeのセッション／週次利用枠とリセットまでの時間を、macOSのメニューバーまたはWindowsのシステムトレイに表示する。利用枠が上限に近づくと色で警告する。Linuxおよび端末専用の利用では端末UIを提供し、メニューバー／トレイ機能はない。

## 目的・背景

- 長い作業の途中で利用枠に達する前に、残量やリセット時刻を把握できるようにする利用状況モニター。投稿はMuseの利用枠をリアルタイム監視すると紹介している。

## 依存関係

- 端末版はPython 3.13をuvx経由で準備できる。データ取得には対象ツールのローカルデータ、または起動中のClaude Desktopが少なくとも一つ必要。

## 実行条件

- macOS 12以降、Windows 10/11に対応。Linuxでは端末UIを利用できる。

対応言語: READMEの案内言語は英語、繁体字中国語、簡体字中国語、日本語、韓国語。これはREADMEの翻訳状況であり、アプリUIの対応言語を示すものではない。（出典: https://github.com/aqua5230/usage）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsは公式GitHub Releasesからusage-windows.zipを取得して展開し、usage.exeを実行する。macOSはHomebrewでbrew install --cask aqua5230/usage/usage、Linuxまたは端末専用ではuvx usage-cliを実行する。利用には対応ツールのローカルデータ等が必要。

## 変更履歴

- 2027-01-01: 初回登録

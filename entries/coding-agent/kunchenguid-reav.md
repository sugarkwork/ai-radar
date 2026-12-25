---
name: "reav"
genre: "coding-agent"
url: "https://github.com/kunchenguid/reav"
repo: "kunchenguid/reav"
license: "MIT"
stars: 432
language: "Python"
created: "2026-12-12"
updated: "2026-12-17"
forks: 47
open_issues: 2
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 18616
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133162824218083614"]
fetched_at: "2026-12-25T23:31:20.230334+00:00"
---

# reav

## 出来ること

- 動画ファイルまたはYouTubeリンクから、カット、ショット長、ビートとの位置関係、音量、画面や音の仕上がりなどを測定し、タイムコード付きの根拠を添えた分析を作成する。制作レシピを作り、タイミングアニマティックを同じ測定ツールで検証し、参照動画と制作動画の差を比較する機能もREADMEに記載されている。

## 目的・背景

- 動画の要約だけでなく、編集や画面・音の選択を測定可能な根拠から読み取り、別の題材向けの制作ルールとして整理するAgent Skillとして説明されている。

## 依存関係

- README記載の基本要件は、画像を扱えるAgent、Node.js 22以降とnpx、uv、ffmpeg/ffprobe、ブラウザー。Pythonスクリプトはuv経由でPython 3.11以降を使用し、初回実行時にPython依存関係をダウンロードする場合がある。

## 実行条件

- Quick Startでは `npx skills add kunchenguid/reav -g` でグローバル導入する。特定Agent向けには `-s reav -a` とAgent名を指定でき、`-g` を省くと現在のプロジェクトに導入する。任意のローカル知覚機能はモデルのダウンロードと数GB規模のディスクまたはメモリーを使う場合がある。動画制作機能は利用可能なローカルツールや外部プロバイダーに依存し、READMEでは有料呼び出し、ダウンロード、インストールの前に見積もりを示して確認すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add kunchenguid/reav -g` を実行する。2. 必要なら `-s reav -a claude-code`、`codex`、`cursor`、`gemini-cli`、`github-copilot` のように対象Agentを指定する。3. Agentを再起動または再読み込みし、動画ファイルかYouTubeリンクを渡して分析や制作レシピを依頼する。

## 変更履歴

- 2026-12-25: 初回登録

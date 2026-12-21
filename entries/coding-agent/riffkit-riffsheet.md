---
name: "riffsheet"
genre: "coding-agent"
url: "https://github.com/riffkit/riffsheet"
repo: "riffkit/riffsheet"
stars: 34
forks: 11
open_issues: 0
size_kb: 42351
language: "Python"
created: "2026-11-27"
updated: "2026-12-05"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2134604729191645471"]
fetched_at: "2026-12-21T00:28:58.553433+00:00"
---

# riffsheet

## 出来ること

- コーディングエージェントが動画をショット単位で分析する。カット時刻、字幕の表示・消失時刻、音量などを測定し、画像に基づく解釈を加える。riffsheet.mdとriffsheet.jsonを出力する。

## 目的・背景

- 動画編集の構成やタイミングを調べ、再制作時に維持すべき要素を整理するためのツール。READMEでは測定値とエージェントによる解釈を区別している。

## 依存関係

- Python 3.9以上、FFmpeg 7以上。音声認識には任意のfaster-whisperと音声モデルが必要。skills CLIを使う場合はNodeが必要。

## 実行条件

- READMEによると、コマンド実行と画像読み取りが可能なClaude Code、Codexなどのエージェント向け。オフライン実行に対応し、アカウントは不要。音声認識の追加設定にはモデルのダウンロードが必要になる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 全体のレポートを日本語に翻訳する場合、依頼に応じて.ja.mdを生成。発話や画面上の語句は動画の言語を維持する。音声認識の日本語対応はこの抜粋では不明。（出典: https://github.com/riffkit/riffsheet）

## 最短手順

- エージェントに「Install the riffsheet skill from https://github.com/riffkit/riffsheet, then break down ~/Downloads/clip.mp4」と依頼する。Nodeがある場合は `npx skills add riffkit/riffsheet` でも導入できる。導入後、動画ファイルを指定してショット別分析を依頼する。

## 変更履歴

- 2026-12-21: 初回登録

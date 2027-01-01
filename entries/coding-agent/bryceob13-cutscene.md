---
name: "cutscene"
genre: "coding-agent"
url: "https://github.com/BryceOB13/cutscene"
repo: "BryceOB13/cutscene"
license: "MIT"
language: "Python"
archived: false
stars: 5
forks: 2
open_issues: 0
size_kb: 35463
created: "2026-11-24"
updated: "2026-12-04"
commits_30d: 1
commits_90d: 68
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2139070953711886376"]
fetched_at: "2027-01-01T22:23:30.452787+00:00"
---

# cutscene

## 出来ること

- 自分の映像素材から、コーディングエージェントが作成したJSON形式の編集リスト（EDL）を検証し、FFmpegで動画をレンダリングします。READMEには、素材の情報取得、コンタクトシート作成、音楽のビート検出、音声の文字起こし、字幕やトランジション等を含む編集、レンダリング結果のチェック、字幕・編集ソフト形式へのエクスポートが記載されています。フレーム・音声・音楽の生成や、Premiere、Resolve、CapCutの操作は行わないと説明されています。

## 目的・背景

- 編集を読み取り・差分確認・再レンダリングできるファイルとして扱い、エージェントが編集作業を進められるようにするツールです。READMEによると、レンダリング後に動画を検査し、出力フレームと元フレームの対応を記録します。

## 依存関係

- READMEのQuickstartではFFmpeg 6以上とuvが必要とされています。エージェント連携にはMCPクライアントを利用できます。

## 実行条件

- READMEに記載された対応OSはmacOSとLinuxです。Claude Code、Codex、stdio経由のMCPクライアント、またはシェルを使えるエージェントから利用できます。Codexの設定例ではサーバー起動・ツール呼び出しのタイムアウト値を設定しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：`git clone https://github.com/BryceOB13/cutscene && cd cutscene` の後、`uv run cutscene demo` を実行します。エージェント連携では、素材フォルダでMCPサーバーを設定し、素材を調査してEDLを作成・検証し、`render`で出力する手順が示されています。

## 変更履歴

- 2027-01-01: 初回登録

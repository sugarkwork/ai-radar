---
name: "OneAsr"
genre: "other"
url: "https://github.com/eclipse005/OneAsr"
repo: "eclipse005/OneAsr"
license: "MIT"
stars: 135
language: "Rust"
created: "2026-07-23"
updated: "2026-12-31"
forks: 11
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 45107
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はOneAsrがQwen3-ASRベースで11言語に対応すると説明するが、READMEは4系統のASRモデルを掲載し、Qwen3-ASRは30言語、11言語はQwen3-ForcedAligner-Ultraの対応数として記載している。 元投稿はOneAsrをQwen3-ASRベース、11言語対応と説明しているが、READMEでは4系統のASRを選択でき、対応言語数はモデルごとに異なると記載。投稿の説明はREADMEの現行記載と一致しない。字幕精度やGPU対応状況の独立実測は未確認。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/fhwofjow51260/status/2125927865858527392"]
fetched_at: "2026-12-31T04:25:45.601274+00:00"
---

# OneAsr

## 出来ること

- 音声・動画を文字起こししてSRT、ASS、VTT、TXTなどに出力するデスクトップアプリ。単語単位のタイムスタンプ、字幕の分割、字幕編集を備えるとREADMEに記載されている。既存のTXT、SRT、VTT、ASS原稿を音声・動画に照合し、認識処理を省いて字幕タイミングを付ける機能もある。

## 目的・背景

- ローカルで音声・動画の文字起こしと字幕作成を行うツールとしてREADMEに説明されている。モデル重みはインストーラーに含まれず、Models画面から取得する方式。READMEは、重み取得後の処理が端末内で行われると説明している。

## 依存関係

- Rust製のネイティブアプリ。文字起こしにはCohere Transcribe 2.0、Qwen3-ASR、Fluid Speech Pro、SenseVoiceSmallなどのモデルを選択でき、モデルに応じてローカルアライナーを使う。モデル重みはModelScopeから取得するとREADMEに記載。個別モデルや実行環境による依存条件の詳細はREADME本文に記載された範囲を参照。

## 実行条件

- READMEに記載された配布対象はWindows x64、Linux x86_64、macOS Apple Silicon。音声・動画の処理はモデル重み取得後にオフラインで実行できるとREADMEは説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEのモデル一覧ではQwen3-ASRが30言語対応とあるが、当該引用箇所に言語名の内訳はなく、日本語の対応を個別には確認できない。（出典: https://github.com/eclipse005/OneAsr）

## 最短手順

- 1. Windowsではoneasr.exe、Linux/macOSではoneasrを起動する。2. Models画面または初回設定でASRモデルを選んで取得し、必要に応じてアライナーも取得する。3. 言語を選び、音声・動画を追加してStartを押す。4. 生成された字幕ファイルを出力先から取得する。既存原稿を使う場合はScript matching画面でメディアと確認済み原稿を追加してStartを押す。

## 変更履歴

- 2026-12-31: 初回登録

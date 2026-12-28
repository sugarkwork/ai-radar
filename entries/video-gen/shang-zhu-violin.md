---
name: "Violin"
genre: "video-gen"
url: "https://github.com/shang-zhu/violin"
repo: "shang-zhu/violin"
license: "MIT"
stars: 1099
language: "Python"
created: "2026-04-07"
updated: "2026-09-04"
forks: 159
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 56185
archived: false
flags: ["unverified"]
risk_notes: "既定構成ではTogether AIのAPIキーが推奨されています。API利用料金や各プロバイダーの利用条件は添付READMEから確認できません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/achxvi/status/2137571782639099968"]
fetched_at: "2026-12-28T17:18:49.901998+00:00"
---

# Violin

## 出来ること

- 動画から音声を抽出し、音声認識、翻訳、吹き替え音声の合成を行い、動画に再結合します。任意でSRT字幕を出力できます。CLI、FastAPIのWebアプリ、Claude Code skillとして利用できます。READMEには33の翻訳先言語、16言語向けの音声選択肢、動画内Q&A、音声ピッカー、6つのスタイルプロファイルが記載されています。

## 目的・背景

- 動画を別の言語に翻訳して吹き替え、字幕付き動画として出力するオープンソースのツールです。

## 依存関係

- ローカル実行にはPython 3.10以降とPATH上のffmpegが必要です。既定構成ではTogether AI APIキーが推奨され、設定に応じてOpenAIまたはElevenLabsのAPIキーも利用します。

## 実行条件

- README記載のローカル導入手順は、uv tool install violinまたはpip install violinです。CLIの例は `violin lecture.mp4 lecture_zh.mp4 --language Chinese`。Webアプリは `violin-api` で起動できます。設定ファイルで各処理段階のプロバイダーを変更できます。

対応言語: READMEは翻訳先を33言語と説明し、例としてChinese、Spanish、Japanese、French、Korean、Italianを挙げています。（出典: https://github.com/shang-zhu/violin）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.10以降とffmpegを用意し、READMEの手順でuvを導入して `uv tool install violin` を実行します。Together AIを使う場合は `TOGETHER_API_KEY` を設定し、`violin 入力動画.mp4 出力動画.mp4 --language Japanese` の形式で実行します。

## 変更履歴

- 2026-12-28: 初回登録

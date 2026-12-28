---
name: "AnviLLM"
genre: "coding-agent"
url: "https://github.com/r00tw00t/AnviLLM"
repo: "r00tw00t/AnviLLM"
license: "unknown"
stars: 48
language: "Rust"
created: "2026-12-26"
updated: "2026-12-28"
forks: 0
open_issues: 3
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 9861
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能値は作者による記載で、独立した実測ではない。Linuxはテスト版とされ、一部機能はWindows限定。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/crazyMLguy/status/2137377942435201199"]
fetched_at: "2026-12-28T12:06:47.358543+00:00"
---

# AnviLLM

## 出来ること

- ローカルモデルを使ったチャットと、指定フォルダー内のファイルの検索・編集を行える。ファイル編集は既定モードで承認を求め、変更の取り消し・やり直しに対応。PDF・DOCX・DOCMのテキスト読み込み、画像入力、チャット履歴を使うローカルRAG、MCPサーバー接続もREADMEに記載されている。

## 目的・背景

- 作者は、インターネット接続がない環境でもAIとプロジェクト作業を進めるため、自分用のターミナルアプリとして開発を始めたと説明している。

## 依存関係

- READMEでは推論エンジンをアプリに内蔵し、llama.cpp、Ollama、LM Studioを別途起動しなくてもよいとしている。既存のローカルサーバーやクラウドAPIへの接続も可能。モデル実行時はモデルデータに加えてGPUとシステムRAMを使用する。

## 実行条件

- README記載の対応OSはWindowsとLinux（Linuxはテスト版）で、macOSには対応していない。内蔵エンジンの対象モデルはQwen4 35B-A3B、Qwen3.5 2B、Qwen3.5 4B。Qwen4の内蔵実行にはNVIDIA GPUが必要で、小型Qwen3.5モデルはCPUでも動作すると記載。ページ確認機能はWindowsのみ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesから対応OS向けの配布物を取得して起動し、設定でローカルモデルを選ぶ。READMEにはモデルの自動調整・取得機能も記載されている。具体的な取得ファイル名や全セットアップ手順は、提供されたREADME本文の範囲では確認できない。

## 変更履歴

- 2026-12-28: 初回登録

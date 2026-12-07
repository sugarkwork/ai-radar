---
name: "Yogurt"
genre: "other"
url: "https://github.com/FrigadeHQ/yogurt"
repo: "FrigadeHQ/yogurt"
license: "MIT"
language: "TypeScript"
created: "2026-11-10"
updated: "2026-12-06"
forks: 410
open_issues: 99
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 33101
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は話者識別がMacのみと述べるが、READMEはZoom・Teams・Meetの話者識別をMac・Windows・Linuxで提供すると記載。READMEの記載に従い、投稿のOS制限の主張は採用しない。 投稿者はREADMEのみを確認し、実際には実行していないと述べている。投稿者による「Windows版は未署名」「話者識別はMacのみ」という記述はREADMEと異なる。READMEではWindowsを含むMac・Windows・Linuxの話者識別を記載している。通信内容の独立検証は未実施。"
stars: 4279
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/neuronxwhite/status/2120845505202983136"]
fetched_at: "2026-12-07T01:50:35.153295+00:00"
---

# Yogurt

## 出来ること

- 会議のマイク音声とPC上で再生される通話音声を録音し、文字起こしと要約をローカルで処理する。会議をまたいだ質問、フォルダー・検索、Markdownへの書き出しに対応。ローカルMCPサーバーを有効にすると、接続したアプリから会議メモ、文字起こし、保存音声、会議のカレンダー情報を参照できる。これらはREADMEの説明であり、独立検証ではない。

## 目的・背景

- 開発元は、会話データを第三者サーバーやアカウントに預けず、PC上で会議記録を扱うことを目的として説明している。READMEによると、モデルのダウンロードと更新確認などのためにオンライン接続する。

## 依存関係

- README記載の構成要素は、文字起こしにwhisper.cpp（対応MacではApple SpeechAnalyzerも使用）、要約・質問にllama.cpp経由のローカルオープンウェイトモデル。モデルは初回にダウンロードする。

## 実行条件

- README記載の最低条件は、Apple silicon搭載MacとmacOS 14.4以降、64-bit Windows 10 version 2004以降、または64-bit LinuxとUbuntu 22.04以降。いずれもメモリ8 GB以上。Windows・Linuxではプライベートなカレンダーリンクを使ってカレンダーを接続する。

対応言語: 会議の文字起こしはREADMEによると99言語を選択可能。言語自動判定モードも記載されている。（出典: https://github.com/FrigadeHQ/yogurt）
日本語対応: 会議音声の文字起こし言語として日本語対応を個別確認できる言語一覧は、提供されたREADME抜粋に含まれていないため不明。（出典: https://github.com/FrigadeHQ/yogurt）

## 最短手順

- README記載の配布手順は、公式GitHubのReleasesからMac・Windows・Linux向けインストーラーを取得するか、Macでは `brew install --cask frigadehq/yogurt/yogurt` を実行する。初回セットアップで文字起こしモデルと要約モデルをダウンロードする。セットアップ後は録音でき、要約モデルの導入後は要約・質問をオフラインで利用できるとREADMEは説明している。

## 変更履歴

- 2026-12-07: 初回登録

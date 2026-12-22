---
name: "AutoClip"
genre: "other"
url: "https://github.com/zhouxiaoka/autoclip"
repo: "zhouxiaoka/autoclip"
stars: 24833
forks: 3059
open_issues: 15
size_kb: 167418
language: "Python"
created: "2025-07-08"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2135205424051982430"]
fetched_at: "2026-12-22T13:30:54.872954+00:00"
---

# AutoClip

## 出来ること

- READMEによると、リンク、ローカル動画、ライブ配信の録画から見どころを抽出し、話者追跡、字幕の焼き込み、カバー生成、縦型動画への再構成を行う。AIエージェント向けのMCPも内蔵する。

## 目的・背景

- ポッドキャスト、インタビュー、ゲーム配信の短尺クリップ制作向け。作者はローカル優先のオープンソースOpusClip代替として紹介している。クラウド提供事業者の利用料金は別途発生し得る。

## 依存関係

- READMEはオフライン構成としてOllamaまたはLM Studioと、WhisperまたはSenseVoiceを挙げている。クラウド利用時は利用者自身のAPIキーを使用する。

## 実行条件

- READMEによると、カットとレンダリングはローカルで実行する。macOS向けHomebrew導入方法が掲載されている。必要なメモリやGPUの条件は添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語READMEへのリンクがある。日本語音声認識や字幕生成の対応条件は添付範囲では不明。（出典: https://github.com/zhouxiaoka/autoclip）

## 最短手順

- macOSでは `brew install --cask autoclip`。READMEの案内では、キーなしで試す場合は「Watch a sample」を選択する。制作時はリンクまたはファイルを入力し、プラットフォームを選択してタスクを開始する。完了後はStudioで字幕を編集できる。

## 変更履歴

- 2026-12-22: 初回登録

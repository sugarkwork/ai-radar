---
name: "agent-caption"
genre: "other"
url: "https://github.com/ahkamboh/agent-caption"
repo: "ahkamboh/agent-caption"
license: "MIT"
stars: 44
language: "Python"
created: "2026-06-23"
updated: "2026-10-26"
forks: 5
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 13731
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/edosan_ai/status/2132083125325037834"]
fetched_at: "2026-12-13T13:28:03.579612+00:00"
---

# agent-caption

## 出来ること

- READMEでは、動画・音声ファイルから音声を文字起こしし、単語単位でタイミングを合わせて字幕を動画に重ねるほか、SRT/VTT出力、字幕スタイル指定、楽曲のボーカル分離を案内している。これらはREADMEの説明で、独立した動作確認ではない。

## 目的・背景

- READMEは、ポッドキャスト、会話、楽曲、短尺動画などへの字幕追加を用途として挙げ、AIコーディングエージェントから利用できる字幕作成ツールとして紹介している。

## 依存関係

- README記載の要件はPython 3.10以上とffmpeg。初回セットアップ時にモデルをダウンロードする手順が案内されている。

## 実行条件

- READMEはWindows・macOS・Linux対応と記載。ディスク容量は約4 GBを目安としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: リポジトリのフォルダをAIコーディングエージェントで開き、必要なら `python setup.py` を実行してセットアップする。次に `python caption.py <file>` を実行する。言語や字幕形式などは `--lang`、`--srt` 等のオプションで指定できる。READMEに掲載された手順であり、ここでは実用・再現性を独立確認していない。

## 変更履歴

- 2026-12-13: 初回登録

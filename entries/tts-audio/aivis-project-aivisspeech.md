---
name: "AivisSpeech"
genre: "tts-audio"
url: "https://github.com/Aivis-Project/AivisSpeech"
repo: "Aivis-Project/AivisSpeech"
stars: 526
forks: 32
open_issues: 1
size_kb: 66790
language: "TypeScript"
created: "2024-03-04"
updated: "2026-12-05"
archived: false
license: "LGPL-3.0"
commits_30d: 19
commits_90d: 64
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/okapi_fukugyo/status/2138804869217821042"]
fetched_at: "2027-01-02T11:24:44.932353+00:00"
---

# AivisSpeech

## 出来ること

- VOICEVOXのエディターUIをベースにした日本語音声合成ソフトウェア。READMEは、AivisSpeech Engineを組み込み、感情豊かな音声を生成できると説明している。Engineが対応する音声合成モデル形式はAIVMX（`.aivmx`）で、対応アーキテクチャはStyle-Bert-VITS2とStyle-Bert-VITS2 (JP-Extra)。

## 目的・背景

- 音声合成モデルを使って日本語音声を生成するデスクトップソフトウェア。READMEによると、AivisSpeechはVOICEVOXのエディターUIをベースにしている。

## 依存関係

- 音声合成には組み込みのAivisSpeech Engineと、対応するAIVMX形式のモデルファイルを使用する。READMEは、AivisSpeechのUIからモデルを追加できると案内している。

## 実行条件

- README記載の対応環境はWindows 10 22H2以降・Windows 11、およびmacOS 13 Ventura以降。起動には1.5GB以上の空きRAMが必要。Intel CPU搭載Macは積極的な動作検証の対象ではない。Engineは日本語音声合成のみ対応し、英語や中国語対応モデルでも日本語以外の音声合成はできない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語の音声合成に対応。（出典: https://github.com/Aivis-Project/AivisSpeech）

## 最短手順

- READMEが案内する公式ダウンロードページからAivisSpeechを入手する。利用方法はREADME内の「使い方」ドキュメントへのリンクを参照する。音声合成モデルはAivisSpeechのUIから追加できる。

## 変更履歴

- 2027-01-02: 初回登録

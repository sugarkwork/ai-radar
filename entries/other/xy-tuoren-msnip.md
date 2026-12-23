---
name: "MSnip"
genre: "other"
url: "https://github.com/xy-tuoren/MSnip"
flags: ["unverified"]
risk_notes: "READMEでは個人利用無料、ライセンス表示はPolyForm Noncommercial。LICENSE本文は未確認。投稿にある空きCPU使用率0%はREADMEにも記載されているが、測定条件は添付範囲では確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "xy-tuoren/MSnip"
stars: 692
forks: 65
open_issues: 14
size_kb: 72465
language: "Swift"
created: "2026-11-12"
updated: "2026-12-23"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/fhwofjow51260/status/2133906822243439010"]
fetched_at: "2026-12-23T10:57:45.468053+00:00"
---

# MSnip

## 出来ること

- 作者のREADMEによると、縦横のスクロールキャプチャ、画像のデスクトップ固定、MP4/GIF録画、ライブ注釈とトリミング、オフラインOCR、数式のLaTeX変換、画像内翻訳、ローカルでの機密情報のマスキングに対応する。

## 目的・背景

- macOSで画面の取得、文字抽出、翻訳をまとめて行うためのネイティブツール。作者は個人利用無料と説明している。

## 依存関係

- READMEではSwiftとmacOS標準フレームワークを使用し、第三者の依存関係はないと説明している。

## 実行条件

- READMEの対応OSはmacOS 14以降。Homebrewまたは公式リリースのZIPから導入できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewで以下を実行する。
```bash
brew tap xy-tuoren/msnip https://github.com/xy-tuoren/MSnip
brew install --cask xy-tuoren/msnip/msnip
```
スクロールキャプチャは⌥F、画像の固定はP、画像内翻訳はY。

## 変更履歴

- 2026-12-23: 初回登録

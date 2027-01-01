---
name: "VoiceDive"
genre: "agent-framework"
url: "https://github.com/KinGao294/voicedive"
repo: "KinGao294/voicedive"
license: "unknown"
language: "Swift"
created: "2026-12-31"
updated: "2027-01-01"
forks: 70
open_issues: 1
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 3862
archived: false
flags: ["unverified"]
risk_notes: "作者による「微信を安定操作」「抢红包」、利用コスト、音声応答などの実機性能・効果の主張は独立検証されていない。配布アプリはAppleの公証が未承認とREADMEに記載。LICENSEの条文全文は提示されたREADME本文に含まれないため、具体的な利用条件は未確認。 GitHub APIでライセンスを確認できていません。"
stars: 354
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/yttySs/status/2138608609336426575"]
fetched_at: "2027-01-01T08:21:44.550977+00:00"
---

# VoiceDive

## 出来ること

- READMEによると、Q+Spaceで音声操作を開始し、Mac上のアプリやウィンドウを音声で操作する。ローカルのMarkdownファイルに記憶を保存する機能、macOS標準の音声合成による応答、操作対象ウィンドウの強調表示、OpenRouter経由のモデル利用が記載されている。微信の操作や红包機能も作者が説明しているが、独立した動作確認はない。

## 目的・背景

- READMEでは、ChatGPT会員を前提とするSkyDiveの利用条件を避け、OpenRouterの従量課金で使えるMac向け音声操作アプリとして説明している。比較、費用、機能の評価はREADMEにおける作者の説明。

## 依存関係

- READMEはSwift 6.2、第三者依存なしと記載。モデル利用にはOpenRouter接続が案内されている。

## 実行条件

- Apple Silicon搭載Mac、macOS 26以降。利用開始にはマイク、画面収録とシステムオーディオ、アクセシビリティの各権限を許可し、OpenRouterへ接続する手順がREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、アプリをインストールして必要なmacOS権限を許可し、OpenRouterへ接続する。Qを押しながらSpaceを押して音声指示を開始する。ソースからビルドする場合はXcode 26を用意し、リポジトリをcloneして`scripts/bundle.sh`を実行する。

## 変更履歴

- 2027-01-01: 初回登録

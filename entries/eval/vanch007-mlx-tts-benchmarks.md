---
name: "MLX TTS Local Benchmark"
genre: "eval"
url: "https://github.com/vanch007/mlx-tts-benchmarks"
repo: "vanch007/mlx-tts-benchmarks"
license: "unknown"
stars: 0
language: "HTML"
created: "2026-07-05"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 75
size_kb: 1591330
archived: false
flags: ["unverified"]
risk_notes: "投稿にある個別モデルのCI値やRTFなどの数値は、提供されたREADME本文では確認できない。README冒頭はv3.1について34モデル、7,331/7,332音声、3種のseed、17競技と記載する一方、保存されたv2説明には開発セット上の探索的代理スコアで正式ランキングではなく、独立テストセット・反復サンプリング・全面的なブラインド聴取がないと記載されている。評価版・数値の詳細はリンク先の方法論資料で未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137160011000467891"]
fetched_at: "2026-12-28T03:12:44.064087+00:00"
---

# MLX TTS Local Benchmark

## 出来ること

- Apple Silicon上でMLXを使ってローカル実行したTTSモデルの比較情報を閲覧できる。概要・選定、モデル比較、音声試聴、能力別レポート、評価方法を掲載。READMEではv3.1を34モデル、7,331/7,332件の実測音声、3種のseed、17競技として説明している。

## 目的・背景

- 同じテスト項目と自動指標で、Apple Silicon上のオープンソースTTSモデルを比較するプロジェクト。READMEには結果閲覧用ページと、比較・試聴ページが案内されている。

## 依存関係

- READMEは評価にMLX、ASR、UTMOS、ECAPA、CAM++などを使うと説明している。v3.1の三審スタックとしてSpeechJudge-GRM-MLX-8bit、WeMM-Video、Qwen-Audio-3.1-Jevを挙げる。評価を再実行するための依存関係一式は、提供されたREADME本文では確認できない。

## 実行条件

- READMEが説明する比較実行環境はApple Silicon上のMLXローカル実行。リポジトリはHTMLとして記録されている。利用者側で評価を再実行するためのOS・環境構築手順は、提供されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の入口ページ（https://vanch007.github.io/mlx-tts-benchmarks/）で概要とモデル別情報を確認し、Compareページで2〜4モデルを比較、Listenページで項目別またはモデル別に音声を聴く。音声や評価データもREADMEの案内するページ・ファイルから参照できる。

## 変更履歴

- 2026-12-28: 初回登録

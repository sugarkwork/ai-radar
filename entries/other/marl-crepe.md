---
name: "CREPE Pitch Tracker"
genre: "other"
url: "https://github.com/marl/crepe"
flags: ["unverified"]
risk_notes: "READMEはハミング音声での性能を個別に確認・保証していない。"
repo: "marl/crepe"
stars: 1431
forks: 192
open_issues: 46
size_kb: 191941
language: "Python"
created: "2017-12-17"
updated: "2024-08-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135089419841396938"]
fetched_at: "2026-12-22T00:05:49.987462+00:00"
---

# CREPE Pitch Tracker

## 出来ること

- 時間領域の音声波形を入力とする単旋律向けピッチトラッカー。コマンドラインからWAVを処理し、時刻、基本周波数（Hz）、有声音の信頼度をCSVに出力できる。投稿者はハミングからのピッチ抽出用途を挙げているが、READMEはハミングでの性能を個別に述べていない。

## 目的・背景

- 深層畳み込みニューラルネットワークを使ったピッチ推定手法。READMEは2018年時点での評価として、pYINやSWIPEより高い性能を主張している。

## 依存関係

- READMEのインストール手順では、TensorFlow 2.0.0以上が未導入の場合にTensorFlowを更新してからCREPEをインストールする。音声のリサンプリングにはresampyを使うと説明されている。

## 実行条件

- README記載の対応入力はWAVファイル。学習音声は16 kHzで、異なるサンプルレートの入力は16 kHzにリサンプリングされる。READMEにはPython 3.6、3.7の表示がある。提供モデルはボーカルおよび楽器音を含むデータセットで学習され、そうした音声で最もよく動作するとREADMEは説明している。GPU利用時は予測が大幅に高速化するとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `pip install --upgrade tensorflow`（TensorFlow 2.0.0以上が未導入の場合）、続けて `pip install crepe`。WAVを処理するには `crepe audio_file.wav` または `python -m crepe audio_file.wav` を実行する。既定の時間刻みは10 msで、`--step-size 50` のように変更できる。

## 変更履歴

- 2026-12-22: 初回登録

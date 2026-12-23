---
name: "Overtone"
genre: "tts-audio"
url: "https://github.com/fakerybakery/overtone"
flags: ["unverified"]
risk_notes: "READMEは実験的リリースで、出力に聞き取れるアーティファクトが残る場合があると記載。投稿の「20 million parameters」はREADMEのsmallモデルの18.7Mと一致せず、READMEではsmallの速度をMPS FP16で約4.2倍リアルタイムと記載している。投稿の「laptop」条件や一般的な実機性能は確認できない。"
repo: "fakerybakery/overtone"
stars: 145
forks: 5
open_issues: 0
size_kb: 6998
language: "Python"
created: "2026-12-12"
updated: "2026-12-13"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/DidoofficialM/status/2135437646742859804"]
fetched_at: "2026-12-23T06:18:09.916326+00:00"
---

# Overtone

## 出来ること

- READMEによると、低ビットレートMP3、AAC、Ogg Vorbis、Opus、ローパス処理されたステレオ音声を、2ステップで48 kHz帯域へ復元する。baseモデルは30.8Mパラメータ、smallモデルは18.7M。READMEにはsmallのMPS FP16速度が約4.2倍リアルタイムとある。

## 目的・背景

- 圧縮または帯域制限されたステレオ音声の帯域を復元するためのモデル。リポジトリには推論コードが含まれる。

## 依存関係

- READMEで依存パッケージの一覧は確認できない。

## 実行条件

- READMEにはPythonパッケージとしてのインストール方法、CLI、Python APIの例がある。モデル重みはHugging Face上のsafetensorsとして案内されている。個別のOS要件や必要な依存パッケージはREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`pip install git+https://github.com/fakerybakery/overtone.git` の後、`overtone input.mp3 output.flac` を実行する。smallモデルを使う例は `overtone input.mp3 output.flac --model small --fp16`。

## 変更履歴

- 2026-12-23: 初回登録

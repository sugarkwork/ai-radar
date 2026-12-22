---
name: "ObsSplat"
genre: "video-gen"
url: "https://github.com/latrixlabs/obs-splat"
repo: "latrixlabs/obs-splat"
license: "Apache-2.0"
stars: 168
language: "Python"
created: "2026-12-16"
updated: "2026-12-21"
forks: 11
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 9851
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Machinedelusion/status/2135136479324360824"]
fetched_at: "2026-12-21T23:34:22.248440+00:00"
---

# ObsSplat

## 出来ること

- 公式READMEはObsSplatを実写映像向けの連続空間・時間動画超解像モデルと説明し、単一の20.21Mパラメータモデルで空間スケール×2・×4・×6・×8、および2つの入力フレーム間の任意時刻のフレームをレンダリングすると記載。幾何処理にはIEEE FP32を使い、その後に学習済み残差を加えるという説明もある。×8のGoProテストクリップ例とPSNR-Y値はREADMEに掲載された作者側の結果であり、独立検証ではない。

## 目的・背景

- 実写映像を高解像度化し、入力フレーム間の時刻のフレームも生成する用途としてREADMEが紹介している。

## 依存関係

- README抜粋では、実行に必要な依存パッケージの一覧を確認できない。

## 実行条件

- README抜粋ではOS、ハードウェア、Pythonのバージョンなどの実行条件を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは`obs-splat` Pythonパッケージとして提供すると記載し、例として`obssplat upscale --scale 8`を示す。入力動画の指定方法やインストールの具体的なコマンドは、確認できたREADME本文からは特定できない。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "Hitfeel"
genre: "other"
url: "https://github.com/villager-dusk/hitfeel"
repo: "villager-dusk/hitfeel"
stars: 6
forks: 0
open_issues: 0
size_kb: 369
language: "JavaScript"
created: "2026-12-13"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132792809161687459"]
fetched_at: "2026-12-26T09:46:56.981785+00:00"
---

# Hitfeel

## 出来ること

- パンチ、アッパーカット、スマッシュと32種類のプリセットを選び、2つの設定を並べて再生・比較できます。ヒット時点で停止し、フレーム送りやタイムライン操作で確認できます。JavaScript、Unity C#、Godot 4向けのフィードバック用サンプラーを出力します。

## 目的・背景

- ヒット時の停止時間や揺れなどを同じアニメーション上で比較し、調整した値をゲーム側で利用するためのツールです。出力はフィードバックのサンプリングを担当し、アニメーション、描画、音声は利用側で用意します。

## 依存関係

- READMEには、インストールやビルド、アカウント、APIキーは不要とあります。オフライン利用はリポジトリを取得してindex.htmlを開く手順です。

## 実行条件

- ブラウザー上で利用できます。ローカル画像はPNG、JPEG、WebPで、最大8 MiBです。READMEによると、Unity C#出力は.NETでテストされUnity内では未テスト、Godot出力はGodot 4.3でテストされています。これらのテスト状況は作者のREADME記載です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Heavy punchを選び、自動再生を止めてシーンをタップして再生します。hitstopを0にして再生し、次に92 msへ戻して比較します。2つの設定を比べるにはHeavy punch vs Supernovaを開き、Contactを押してフレーム送りを行います。自分の画像はAdd spriteから読み込み、JavaScript出力はCopy codeから取得できます。

## 変更履歴

- 2026-12-26: 初回登録

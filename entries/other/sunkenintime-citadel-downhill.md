---
name: "Citadel Downhill"
genre: "other"
url: "https://github.com/SunkenInTime/citadel-downhill"
repo: "SunkenInTime/citadel-downhill"
license: "MIT"
stars: 14
language: "TypeScript"
created: "2026-12-06"
updated: "2026-12-23"
forks: 2
open_issues: 2
commits_30d: 52
commit_cadence: "daily"
commits_90d: 52
size_kb: 93931
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131705643946140046"]
fetched_at: "2026-12-27T09:50:09.033346+00:00"
---

# Citadel Downhill

## 出来ること

- READMEでは、WebGPU対応ブラウザーで遊ぶダウンヒルバイクゲームとして紹介されています。レース、タイムアタック、ラインやトリックで採点するモード、地形が生成され続けるモード、編集可能な練習コースがあります。Sandboxでは練習地点や障害物を選び、パーツ・助走距離・サイズを変更して「Apply & ride」で再試行できます。

## 目的・背景

- アルプスの草地や白い城塞を舞台に、コースを走り、ジャンプやトリックを試せるゲームです。READMEには、Blenderスクリプトで景観・自転車・ライディング装備を生成するとあります。

## 依存関係

- README記載の技術要素はTypeScript、Three.js（`three/webgpu`、TSLノードマテリアル）、Viteです。レースサーバーにはCloudflare WorkerとDurable Objectを使うと説明されています。

## 実行条件

- 投稿本文ではWebGPUが必要で、現行のデスクトップ版ChromeまたはEdgeを推奨しています。READMEはブラウザーでのプレイ先としてbike.daracloud.ukを案内し、開発・プレビューサーバーでの確認手順も記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのSandbox手順では、スタート地点で「Sandbox」を選ぶかゲームURLに`?park=yard`を付けます。Wで最初のランプを登り、2回目に黄色い縁でSpaceを試してジャンプ距離を比較します。障害物の編集はBで開き、パーツや助走距離、サイズなどを調整して「Apply & ride」で再試行します。コースの編集対象として`src/world/course/yard.ts`などが案内されています。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "Multikart WM"
genre: "3d-motion"
url: "https://github.com/Dere-Wah/multikart-wm"
repo: "Dere-Wah/multikart-wm"
license: "MIT"
stars: 6
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 10789
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順・機能説明を掲載。動作は独立検証していません。学習にはLinux、NVIDIA GPU、mise、Mario Kart DS (USA) の利用者自身のROMが必要とREADMEに記載されています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2137152284890992820"]
fetched_at: "2026-12-27T17:55:52.720231+00:00"
---

# Multikart WM

## 出来ること

- READMEによると、プレイヤーごとのキー入力からレース状態を毎秒15回予測するtransition modelと、各プレイヤー視点を描画するrendererで構成されます。コースごとにモデルを用意し、最大8人のマルチプレイヤーデモを実行できます。

## 目的・背景

- Mario Kart DSのレースを題材に、ゲームコードを実行時に使わず、学習したworld modelで複数プレイヤーのレース状態と視点を生成するプロジェクトです。Nintendoとは無関係のファンプロジェクトとREADMEに記載されています。

## 依存関係

- README記載: mise。学習・実行条件としてLinux、NVIDIA GPU、利用者自身のMario Kart DS (USA) ROMが必要です。

## 実行条件

- Linux、NVIDIA GPU、mise、および `roms/mkds.nds` に置いたMario Kart DS (USA) のコピーが必要とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `mise trust && mise install && mise run install` を実行し、`TRACK=waluigi_pinball mise run demo:record` でデモ用レースを記録、`TRACK=waluigi_pinball mise run demo:weights` でモデルとレースを準備し、`TRACK=waluigi_pinball mise run demo` でデモを起動します。学習ガイドは `skills/train-a-course`、ローカルデモガイドは `skills/local-demo`。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "G-STAR"
genre: "image-gen"
url: "https://github.com/DAGroup-PKU/G-STAR"
repo: "DAGroup-PKU/G-STAR"
license: "MIT"
stars: 34
language: "Python"
created: "2026-10-25"
updated: "2026-11-24"
forks: 1
open_issues: 2
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 9
size_kb: 37305
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク値と生成時間はREADME記載の著者報告です。独立した再現確認はしていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/ai_hakase_/status/2121514232185290910"]
fetched_at: "2026-12-14T03:42:32.947261+00:00"
---

# G-STAR

## 出来ること

- 離散自己回帰型の画像生成向けに、空間圧縮とグループサイズを協調させるG-STARフレームワークを提供します。READMEは、テキストからの画像生成、指示による画像編集、画像理解に対応すると説明しています。推論コードと、事前学習・教師ありファインチューニング（SFT）の学習コードが公開されています。

## 目的・背景

- 画像トークン列を短くすると各トークンが保持できる情報が不足し、忠実度を保つために列を長くすると自己回帰デコードが遅くなるという課題に対し、READMEは空間圧縮率に応じて各位置の離散コード数を増やす設計を説明しています。

## 依存関係

- READMEの概要はQwen3バックボーン、埋め込みブリッジ、画像ヘッドを説明しています。Python 3.12およびPyTorch 2.6の表示があります。詳細な追加依存関係は、提示されたREADME本文からは確認できません。

## 実行条件

- READMEは、1024×1024画像の生成時間について、単一のNVIDIA H200、バッチサイズ1、BF16の条件を示しています。これは著者によるベンチマーク条件であり、他の環境での実行可否や速度は確認できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME本文には具体的なインストール・実行コマンドが含まれていないため、ここでは手順を記載できません。READMEは別資料としてInstallation & Usageを案内していますが、その内容は今回の入力資料では確認していません。

## 変更履歴

- 2026-12-14: 初回登録

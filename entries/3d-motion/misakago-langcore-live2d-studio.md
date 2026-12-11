---
name: "LangCore Live2D Studio"
genre: "3d-motion"
url: "https://github.com/Misakago/langcore-live2d-studio"
flags: ["unverified"]
risk_notes: "READMEではコードのライセンスをAGPL-3.0、アセットのライセンスをCC BY-NC-ND 4.0として別々に案内している。キャラクター画像などの利用時はアセット側の条件を確認すること。実用性や再現性は独立検証していない。"
repo: "Misakago/langcore-live2d-studio"
stars: 1786
forks: 164
open_issues: 12
size_kb: 34051
language: "TypeScript"
created: "2026-12-09"
updated: "2026-12-11"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/bei351009016/status/2130710743255220453"]
fetched_at: "2026-12-11T02:41:59.287922+00:00"
---

# LangCore Live2D Studio

## 出来ること

- READMEによると、1枚のキャラクターシートを47個のRGBAレイヤーに分解し、Live2Dリグを作成するブラウザー向けスタジオ。Nano Banana 3、WebGL2、カスタムFFD、Physics3、MediaPipeによるARKit 52顔追跡を使う構成を掲げている。これらはREADMEに記載された機能説明であり、独立した動作確認ではない。

## 目的・背景

- READMEは、キャラクターシートからLive2Dキャラクターを作成し、ブラウザー上で動かすプロジェクトとして紹介している。既存キャラクターの作例をCommunity Workshopに掲載し、利用者が作成したキャラクターの投稿方法も案内している。

## 依存関係

- READMEは「zero-SDK」「browser-native WebGL2」と説明し、顔追跡にMediaPipeを使うとしている。詳細な依存パッケージやバージョンは、添付READMEの記載範囲では確認できない。

## 実行条件

- READMEにはデスクトップ・モバイル向けのライブデモが案内されている。ローカル顔追跡はMediaPipe ARKit 52を使うと記載されているが、対応ブラウザー、必要な端末性能、ローカル実行の具体的な条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、Studioで「You next 🍌」をクリックしてプロンプトをコピーし、Antigravityに貼り付ける。付属のnb3-live2d-studioスキルに従い、最初にデザインシートを用意する。これはREADME記載の手順で、実用性・再現性は未確認。

## 変更履歴

- 2026-12-11: 初回登録

---
name: "Video to Game"
genre: "coding-agent"
url: "https://github.com/lovisdotio/video-to-game"
repo: "lovisdotio/video-to-game"
license: "MIT"
stars: 854
language: "HTML"
created: "2026-10-29"
updated: "2026-10-29"
forks: 114
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 25306
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/songsong/status/2123688060122804270"]
fetched_at: "2026-12-25T13:45:47.624842+00:00"
---

# Video to Game

## 出来ること

- ゲームプレイ動画をゲームの設計資料として分析し、見た目・カメラ・中心となる仕掛けをまとめて、ブラウザーで遊べるゲームを作るためのcoding-agent向けスキル。READMEの説明では、動画をフレーム、コンタクトシート、色パレット、カット時刻に分解し、画像・3Dモデル・効果音・音楽をfalで生成、Three.jsでゲームを実装し、エージェントがキーボードでプレイして録画する。

## 目的・背景

- READMEは、エージェントにゲームの見た目を任せると灰色の箱や扱いにくいカメラになりやすいという課題に対し、動画モデルが作った短い動画をデザイン資料として使い、エージェントにゲームを合わせる方針を説明している。作者の報告では、10〜15秒のMiniMax H3 Max動画から31本のゲームを制作し、falの1,013回の呼び出しに合計202 USDを費やした。これはREADME記載の制作例であり、独立した実測ではない。

## 依存関係

- READMEによると、アセット生成にfalを使い、実装にはThree.jsを使う。動画解析やプレイ録画にはREADMEに記載されたPythonスクリプトとNode.jsスクリプトが登場するが、必要な依存パッケージやバージョンの詳細は提示されたREADME本文から確認できない。

## 実行条件

- READMEはClaude Code、Codex、Cursor、Geminiなどのcoding agentで利用できると説明し、生成ゲームはブラウザーで遊べるとしている。エージェントやモデルの各バージョン、必要なAPI設定、実行環境の詳細はREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ゲームプレイ動画を用意し、`study_video.py`でフレーム、コンタクトシート、色パレット、カット時刻を調べる。
2. 名前付きフレームを参照して、カメラ、主人公、中心となる仕掛け、見た目、重要な場面の仕様をまとめる。
3. falと`fal_asset.py`を使い、動画のフレームに合わせた画像、3Dモデル、リグ・アニメーション、音声を生成する。
4. Three.jsでゲームを実装し、動画とゲームの対応する場面を比較しながら見た目を調整する。
5. キーボード操作のシナリオでプレイし、`record_play.mjs`で録画する。`best_window.py`で活気のある区間を選び、落下、壁への衝突、動きのない区間を修正する。

以上はREADME記載の手順であり、実用性・再現性は独立確認されていない。

## 変更履歴

- 2026-12-25: 初回登録

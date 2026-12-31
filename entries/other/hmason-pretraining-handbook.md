---
name: "Training an LLM from scratch: a pre-training handbook"
genre: "other"
url: "https://github.com/hmason/pretraining-handbook"
repo: "hmason/pretraining-handbook"
license: "unknown"
stars: 466
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
forks: 118
open_issues: 1
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 348
archived: false
flags: ["unverified"]
risk_notes: "READMEは内容が機械生成であると作者が説明している。記載された手順や結果の実用性・再現性は独立確認していない。README上でライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Ryrenz/status/2138456076500578506"]
fetched_at: "2026-12-31T05:11:14.931879+00:00"
---

# Training an LLM from scratch: a pre-training handbook

## 出来ること

- READMEが案内する章・ラボを通じ、LLMの事前学習、トークナイザーやアーキテクチャの設計比較、学習のデバッグ、学習後のモデル実行、評価・配信・リリースを学べる。単体GPU、Mac Studio、レンタルNVIDIAクラスターを対象とする構成が記載されている。

## 目的・背景

- 作者は、特定タスク向けのLLMを各種アーキテクチャでスクラッチ学習した経験をもとに、必要なデータや計算資源を見積もりながら実験を学びにつなげるハンドブックとして作成したと説明している。READMEによれば本文は機械生成で、作者のモデル作成方針を一部加え、別モデルにレビュー・拡張を依頼したもの。

## 依存関係

- READMEには依存関係の一覧がない。

## 実行条件

- READMEが示す対象環境は、単体のRTX 3090を測定基準とする構成、512 GB Mac Studio (M5 Ultra)、およびレンタルNVIDIAクラスター。個々の章やラボに必要なソフトウェア、バージョン、設定はREADMEだけでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Start with the executable labs」から実行可能なラボへ進み、学習予算を決める前にChapter 20を読むよう案内されている。詳細な実行コマンドはREADMEに記載されていない。

## 変更履歴

- 2026-12-31: 初回登録

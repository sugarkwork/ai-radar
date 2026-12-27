---
name: "AuK"
genre: "tts-audio"
url: "https://github.com/Tencent-Hunyuan/AuK"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEでライセンスの条件を確認できず、measuredでもunknown。投稿にあるAuK-Flashの推論速度「最大4.5倍」は、確認できたREADME本文に比較条件を含む根拠がないため、確認済みの性能として扱わない。 GitHub APIでライセンスを確認できていません。"
repo: "Tencent-Hunyuan/AuK"
stars: 1661
forks: 134
open_issues: 3
size_kb: 22163
language: "Python"
created: "2026-08-19"
updated: "2026-12-23"
archived: false
commits_30d: 7
commits_90d: 26
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2131399858695123335"]
fetched_at: "2026-12-27T16:31:15.664377+00:00"
---

# AuK

## 出来ること

- 公式READMEでは、自然言語の指示を使う統一インターフェースで、ゼロショットおよび指示ベースの音声合成、音声内容・音響・パラ言語編集、音声強調、音源分離を提供すると説明。例として、発話内容の置換・挿入・削除、ピッチ・速度・音量の調整、感情や声質の変更、訛りの低減、笑い声など非言語音の追加・削除、通常発話とささやきの変換が挙げられている。AuK-Flashは蒸留モデルで、4ステップ推論向けとREADMEに記載。各機能の品質や投稿記載の最大4.5倍という速度は独立に確認していない。

## 目的・背景

- READMEはAuKを音声生成・編集の1.5B基盤モデルと説明し、複数の音声タスクを共通の自然言語指示インターフェースで扱う設計としている。

## 依存関係

- 確認できたREADME本文には、依存パッケージの一覧や必要バージョンを特定できる情報がない。

## 実行条件

- READMEにはAuKとAuK-Flashの重み配布先としてHugging FaceとModelScopeが記載されている。確認できた本文からは、必要なGPU・メモリ、対応OS、実行時の依存条件を特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの目次にはインストール、重みの取得、CLI推論、対話型Gradioデモ、ComfyUI、Python APIの案内があるが、提供されたREADME本文は各手順の記載前に途切れているため、具体的な実行コマンドは確認できない。

## 変更履歴

- 2026-12-27: 初回登録

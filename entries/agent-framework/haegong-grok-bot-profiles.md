---
name: "Grok Bot Profiles"
genre: "agent-framework"
url: "https://github.com/HAEGONG/grok-bot-profiles"
repo: "HAEGONG/grok-bot-profiles"
license: "CC-BY-4.0"
stars: 71
language: "unknown"
created: "2026-08-25"
updated: "2026-08-27"
forks: 16
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 133
archived: false
flags: ["unverified"]
risk_notes: "投稿の「146 templates」「$28,700相当」「700超がGitHubで稼働」という主張はREADMEでは確認できない。READMEのQuick startに掲載されているプロフィールは4件。投稿者の価格・稼働数の主張は未確認。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Bober_smart/status/2121961401363169571"]
fetched_at: "2026-12-19T06:17:30.250104+00:00"
---

# Grok Bot Profiles

## 出来ること

- READMEは、Grok Bot向けの役割別プロフィール集と説明している。各プロフィールには担当する仕事、成果物、権限の境界が定義される。開発用の例として、仕様作成、バグ再現、PR作成、PR検証の4プロフィールが掲載されている。

## 目的・背景

- 責任の曖昧な汎用エージェントを避け、仕様作成・調査・実装・検証を分ける設計。READMEは、ボットが自分の作業を自分で承認しないようにすること、承認と引き継ぎを分離することを設計方針として説明している。

## 依存関係

- README記載の導入手順では、Grok Botを作成し、プロフィールのSetup prompt URLを最初のメッセージとして送る。ボットから求められた際にGitHubを接続する。

## 実行条件

- READMEによると、Grok Botはローカルファイルをインポートしない。SETUP.mdがプロフィールを取得してName、Title、Descriptionを設定する。PR ProducerとPR Verifierは別々のボット・会話にし、同じグループチャットに置かない設計。READMEは両者が同じコンピューターとブラウザーセッションを共有すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 新しいGrok Botを作成する。2. 対象プロフィール表からSetup promptのURLをコピーし、ボットへの最初のメッセージとして送る。3. ボットが求めたらGitHubを接続する。4. プロフィールREADMEにあるFirst taskを送る。PROFILE.mdをDescriptionへ手動で貼り付けない。

## 変更履歴

- 2026-12-19: 初回登録

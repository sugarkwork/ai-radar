---
name: "Auto-xhs"
genre: "agent-framework"
url: "https://github.com/zr9959/auto-xhs"
repo: "zr9959/auto-xhs"
license: "MIT"
stars: 44
language: "Python"
created: "2026-10-14"
updated: "2026-12-18"
forks: 9
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 22
size_kb: 3059
archived: false
flags: ["unverified"]
risk_notes: "unverified。動作・実用性・再現性は未確認。作者はMuseでの運用を報告しているが、DotsとGrok Botは作者自身による動作確認も未実施。アカウントの安全性は保証されない。各SNSモジュールには手動工程や自動操作の制限がある。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/kanta13jp1/status/2134125427585409165"]
fetched_at: "2026-12-22T14:46:47.339925+00:00"
---

# Auto-xhs

## 出来ること

- READMEによると、小紅書の話題探し、台本作成、動画制作、投稿、コメント返信をAIエージェントのブラウザーで進める構成。Douyin、X、YouTube、WeChat公式アカウント、LinkedIn、Reddit向けの独立モジュールもある。WeChatは最終投稿が手動、LinkedInは自動化が下書きに限定されると説明されている。

## 目的・背景

- SNS運用の素材探しから投稿後の対応までを一連の工程として扱う。動画は台本を最大30秒の区間に分け、動画モデルで生成したクリップをffmpegで結合する。作者は投稿前の確認を推奨している。

## 依存関係

- READMEにはMuse、Dots、Grok Botのクラウドエージェントとそのブラウザー、動画生成モデル、ffmpegが登場する。利用するエージェントやモジュールにより条件が異なる。完全な依存パッケージ一覧は添付READMEでは確認できない。

## 実行条件

- 作者によれば小紅書のアカウントをエージェントが使うブラウザーで一度ログインする。推奨は投稿前に確認する半自動モード。READMEではDotsにChatGPT ProまたはBusiness Premiumが必要と説明されている。OSの要件は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するエージェントのadapters配下のガイドと対象SNSの制限を読む。小紅書アカウントにブラウザーでログインし、セットアップ時に運用モードを選ぶ。半自動では動画・カバー・本文を確認してから投稿する。具体的なインストールコマンドは添付READMEに記載されていない。

## 変更履歴

- 2026-12-22: 初回登録

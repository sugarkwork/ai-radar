---
name: "EasyConcertKorea"
genre: "other"
url: "https://github.com/brokenleg13/selfuse-ticket-bot"
repo: "brokenleg13/selfuse-ticket-bot"
license: "unknown"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文はタイ・韓国の票務平台向けと紹介しているが、READMEではThaiTicketは2026-11から保守停止としてarchiveへ移動済みと説明している。 作者は自動予約により各プラットフォームでアカウント停止となる可能性を明記している。READMEではThaiTicketは2026-11から保守停止とされる。リポジトリのライセンスは確認できず、利用・再配布条件は不明。 GitHub APIでライセンスを確認できていません。"
stars: 471
forks: 64
open_issues: 4
size_kb: 10080
language: "JavaScript"
created: "2025-06-26"
updated: "2026-11-16"
archived: false
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/momoai_daily/status/2123697889591627928"]
fetched_at: "2026-12-25T18:32:32.363027+00:00"
---

# EasyConcertKorea

## 出来ること

- 作者によると、Interpark、YES24、Melon向けのチケット取得補助プラグイン。公演リンク、日時、区域、枚数などを設定し、ページ上で開始・一時的な手動操作への切替・再開・停止を行う手順がREADMEに記載されている。作者は商用級の抢票能力ではなく、余ったチケットを拾う用途向けとしている。

## 目的・背景

- 作者は既存プロジェクトをforkして必要な機能を追加したと説明。問題発生時には購票ページのURL、状況、状態表示を使い、調試ガイドに沿ってAgentがブラウザーをデバッグする手順を案内している。

## 依存関係

- READMEのQuick StartではNode.jsを確認し、`npm ci --prefix ticket-bot-plugin`を実行する手順を案内している。具体的なNode.jsのバージョンや、追加サービスの必須条件はREADME本文から確認できない。

## 実行条件

- READMEはローカルへのデプロイとChromeでのプラグイン読み込みを案内している。認証情報やWebhookなどを利用者が入力するケースがあり、ログインやプラットフォーム上の操作は利用者側で行う説明。作者は自動化利用によるアカウント停止の可能性を警告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startは、Node.jsを確認して依存関係をインストールし、AgentにリポジトリのAGENTS.md、デバッグガイド、プラットフォーム説明を読ませる手順を示す。利用者が対象プラットフォーム、公演リンク、日時、区域、枚数を指定し、Chromeへの読み込みなど利用者自身が行う操作を確認する流れ。READMEは`npm test --prefix ticket-bot-plugin`も案内している。

## 変更履歴

- 2026-12-25: 初回登録

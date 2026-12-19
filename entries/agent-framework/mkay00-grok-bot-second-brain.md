---
name: "Five Grok Bots, one vault"
genre: "agent-framework"
url: "https://github.com/mKay00/grok-bot-second-brain"
repo: "mKay00/grok-bot-second-brain"
license: "unknown"
stars: 76
language: "TypeScript"
created: "2026-08-30"
updated: "2026-08-30"
forks: 23
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 139
archived: false
flags: ["unverified"]
risk_notes: "投稿が紹介する146テンプレート、価格、GitHubでの稼働数は添付READMEで確認できない。このリポジトリのREADMEは5ボットの個人用ナレッジ・アクションシステムの計画として説明しており、ライブシステムやインストーラーではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Bober_smart/status/2121961401363169571"]
fetched_at: "2026-12-19T06:15:44.105853+00:00"
---

# Five Grok Bots, one vault

## 出来ること

- READMEの手順では、Grok Bot上にConductor、Capture、Memory、Ops、Researchの5つの役割別ボットを作成し、共有保管庫とグループチャット、回答内容に応じたルーティンを設定する。セットアップでは質問票、プロンプト作成、空の保管庫コピー、必要なコネクター設定、各ボットの作成、初回タスクテストなどを行う。READMEは、このリポジトリをライブシステムやUI操作を自動化するインストーラーではなく、セットアップ計画とテンプレートとして説明している。

## 目的・背景

- 個人用のナレッジ・アクションシステムを、共有Grok Bot環境の5ボットと1つの保管庫で構成する計画。READMEは26ボット構成を採らない方針を示す。

## 依存関係

- README記載の対象プランはSuperGrok Plus、SuperGrok Heavy、Cursor Pro+、Cursor Ultra、Cursor Teams StandardまたはPremium。Grok Botが利用可能であることを前提とし、ボット作成、teach-a-task、ルーティン設定にはデスクトップアプリが必要とされる。コネクターやGraphiti構成は選択内容に応じて必要。

## 実行条件

- READMEによるとGrok Botへの接続端末はMac、WindowsまたはiPhone。公式Linuxデスクトップアプリはない。セットアップ、ボット作成、ルーティン設定は共有コンピューター上で行い、アカウントに設定済みのタイムゾーンを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 共有コンピューターにリポジトリを置き、PLAN.mdの順で質問して回答を得る。src/fill.tsに従ってセットアップ用プロンプトを作成し、vault-template/を選択したパスにコピーする。必要なら先にコネクターを設定し、Grok Botのデスクトップアプリで5つのボットを作成してグループチャットに追加する。回答に応じたルーティンを作成し、初回タスクテストを実施する。最後に、選択した方法で保管庫のオフボックスコピーを作成する。READMEは詳細な質問項目やボット説明文をPLAN.mdに置いている。

## 変更履歴

- 2026-12-19: 初回登録

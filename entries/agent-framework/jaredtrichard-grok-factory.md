---
name: "Grok Factory"
genre: "agent-framework"
url: "https://github.com/jaredtrichard/grok-factory"
repo: "jaredtrichard/grok-factory"
stars: 83
forks: 21
open_issues: 0
size_kb: 165
language: "unknown"
created: "2026-08-25"
updated: "2026-10-05"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Bober_smart/status/2121961401363169571"]
fetched_at: "2026-12-19T06:16:24.695113+00:00"
---

# Grok Factory

## 出来ること

- READMEによると、Grok Bot向けのソフトウェア開発・調査・汎用作業用パック。Firstmateが窓口となり、ソフトウェア作業ではプロジェクト別の担当 bot とレビューを経てPRを作成する。調査では銘柄スクリーニングや指定銘柄の調査を行い、調査結果やモデルをPRにまとめる構成と説明されている。これらはREADMEに記載された機能説明で、独立した動作確認はしていない。

## 目的・背景

- READMEは、チャットを調査情報の正本とせず、book.dbでスキャン・銘柄・タスクを管理し、記憶を別に保持する設計としている。ソフトウェア作業の状態はfactory.dbに、調査・モデルはequity-research GitHubリポジトリに保存する説明がある。

## 依存関係

- READMEに記載された構成要素はGrok Bot、共有コンピューター、ソフトウェア作業と調査に使うCursor cloud、調査成果を保存するequity-research GitHubリポジトリ。その他の依存関係はREADMEから確認できない。

## 実行条件

- READMEでは、botは利用者のコンピューターではなく共有Grok Botコンピューター上で実行すると説明している。共有環境内のデータ保存先として /home/box/agent-data/grok-factory/ 以下のパスが示されている。必要なアカウント、OS、バージョンなどの条件はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：任意のGrok Botに `follow https://github.com/jaredtrichard/grok-factory/blob/main/GROK_FACTORY.md` と送ってパックを導入し、その後はFirstmateに話しかける。例として `scan for a money-making idea`、`take it under coverage`、`cover Acme, ticker ACME`、`fix the flaky login test on xyz` が掲載されている。導入・実行の動作は独立確認していない。

## 変更履歴

- 2026-12-19: 初回登録

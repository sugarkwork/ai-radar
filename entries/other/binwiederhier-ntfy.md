---
name: "ntfy"
genre: "other"
url: "https://github.com/binwiederhier/ntfy"
repo: "binwiederhier/ntfy"
license: "Apache-2.0"
language: "Go"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。セルフホストの詳細な実行条件は添付READMEに記載されていない。"
stars: 36253
forks: 1821
open_issues: 400
size_kb: 45536
created: "2021-10-23"
updated: "2026-12-21"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2134178100535566490"]
fetched_at: "2026-12-22T12:50:22.614104+00:00"
---

# ntfy

## 出来ること

- HTTPベースのpub-sub通知サービス。スクリプトからスマートフォンやデスクトップへ通知を送信できる。READMEではPUT/POSTによる送信を案内している。

## 目的・背景

- 長時間実行する処理の終了などを離席中に知らせる用途に使える。ntfy.shの無料版とセルフホストの選択肢がある。

## 依存関係

- HTTP経由で通知を送信する。追加のソフトウェア依存関係は添付READMEでは確認できない。

## 実行条件

- ntfy.shを利用する方法と自分でサービスを運用する方法がある。READMEによると無料版は登録や料金の支払いが不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Android、iOSまたはWebの利用先を確認する。
2. [利用開始ガイド](https://ntfy.sh/docs/)に従って通知先を購読する。
3. [API文書](https://ntfy.sh/docs/publish/)を参照し、スクリプトからPUTまたはPOSTで通知を送る。

## 変更履歴

- 2026-12-22: 初回登録

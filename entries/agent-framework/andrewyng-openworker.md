---
name: "OpenWorker"
genre: "agent-framework"
url: "https://github.com/andrewyng/openworker"
repo: "andrewyng/openworker"
license: "MIT"
stars: 23451
language: "Python"
created: "2026-07-20"
updated: "2026-12-13"
forks: 3384
open_issues: 505
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 51288
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・安全性の説明は作者側の記述であり、実用性や再現性は独立に確認していない。投稿の18.6K starsは提供された測定値23,451と異なるが、時点の違いか誤記かは確認できない。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/RoundtableSpace/status/2121479489930572070"]
fetched_at: "2026-12-13T20:25:21.015275+00:00"
---

# OpenWorker

## 出来ること

- OpenWorker Desktop Appは、調査、文書作成、コードレビューなど、デスクトップ上の作業を行うAIエージェントアプリとしてREADMEに説明されている。READMEは、会議メモから要点・未解決事項・次の手順をまとめたbriefを作成する例や、コード・依存関係のスキャン、クラウド設定のレビュー、インシデント調査を挙げている。セキュリティ上の指摘に対する修正案は、承認前に再スキャンしてレビューすると作者は説明している。

## 目的・背景

- 既存のデスクトップツールやファイルを使う日常業務を、依頼から成果物まで進めるためのデスクトップアプリ。READMEによると、モデルや連携先を選び、エージェントの操作に対する承認方法を設定できる。アプリ本体、会話、連携トークン、モデルキーはローカルに保存するというプライバシー説明もある。

## 依存関係

- クラウドモデルのプロバイダーまたはOllamaなどのローカルモデルを設定して使う。外部サービスとの連携は任意で、READMEの初回タスク例では接続済みアプリを必要としない。

## 実行条件

- README記載のデスクトップアプリ配布対象はmacOS 12以降（Apple Silicon）とWindows 10/11（x64）。macOS版は署名・公証済み、Windows版は未署名でSmartScreen警告が出ると記載されている。アプリはopen beta。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの初回タスク例：1) Settings → Models & Keysでクラウドプロバイダーまたはローカルモデルを接続する。2) テキストまたはMarkdownのメモが入ったフォルダへのセッションアクセスを設定する。3) 会議メモから決定事項・未解決事項・次の手順を含む1ページのbriefを作りbrief.mdとして保存するよう依頼し、ツールの動作を確認する。承認要求を確認してから続行し、作成後にbrief.mdを確認する。READMEは、元のメモを変更せず、briefの書き込み前に確認を求める依頼文を例示している。

## 変更履歴

- 2026-12-13: 初回登録

---
name: "go-bot"
genre: "agent-framework"
url: "https://github.com/xyc999-ai/go-bot"
repo: "xyc999-ai/go-bot"
stars: 1504
forks: 88
open_issues: 5
size_kb: 176342
language: "Go"
created: "2026-11-15"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 94
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Ryrenz/status/2126226032785035557"]
fetched_at: "2027-01-01T08:14:09.965169+00:00"
---

# go-bot

## 出来ること

- READMEによると、役割の異なる複数Botをチームで動かし、コーディネーターが作業をまとめたり、Bot間で依頼を引き継いだりできる。自然言語で個人用のダッシュボード、プランナー、ツール、3Dゲームを作成して会話で調整するSpace機能、設定したプロバイダーを使うWeb検索、Chromiumによるページ操作・フォーム入力・スクリーンショット取得、画像生成・編集、Office文書の読み書き、会話をまたぐ記憶を掲げている。

## 目的・背景

- READMEは、ローカルで動かすセルフホスト型のパーソナルエージェントで、個人利用・開発・テスト向けのオープンソース代替として紹介している。会話の文脈を保持し、ユーザーの関心に関連する情報やアイデアを提示することを目指すとしている。これらの効果はREADMEの説明であり、独立した実測ではない。

## 依存関係

- READMEは、Web調査に設定済みの検索プロバイダーを使い、ブラウザー操作にChromiumを使うと説明している。その他の依存関係は、添付READMEの範囲では確認できない。

## 実行条件

- READMEによると、Dockerでローカル実行できる。ControllerはHTTPおよびSSE APIを提供し、Webクライアントを同梱する。デスクトップクライアントは同じコンピューター上のControllerに接続し、iOS・Androidは到達可能なController URLに接続する。具体的なOS要件、必要な外部サービス、APIキー等の条件は添付READMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはQuickstartを起点にControllerを起動するよう案内している。起動後、同梱Webクライアントをブラウザーで開くか、Controller URLに対応クライアントを接続する。Quickstart本文が添付されていないため、具体的なコマンドや設定値は確認できない。

## 変更履歴

- 2027-01-01: 初回登録

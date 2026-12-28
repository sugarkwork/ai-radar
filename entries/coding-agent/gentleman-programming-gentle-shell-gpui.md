---
name: "Gentle Shell"
genre: "coding-agent"
url: "https://github.com/Gentleman-Programming/gentle-shell-gpui"
repo: "Gentleman-Programming/gentle-shell-gpui"
license: "MIT"
stars: 860
language: "Rust"
created: "2026-11-06"
updated: "2026-12-28"
forks: 158
open_issues: 714
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 28982
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、接続マシンごとのエージェント間メッセージ送信は初期状態で無効、Windows上のエージェントは他マシンへ送信できる一方で他マシンからの送信を受けられないとされています。投稿抜粋が述べる最新のモバイル操作の実機未テスト状況は、添付READMEでは確認できません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/maduraigak/status/2137486572282863658"]
fetched_at: "2026-12-28T10:50:22.272049+00:00"
---

# Gentle Shell

## 出来ること

- READMEによると、Gentle Shellのネイティブデスクトップワークスペースとして、ターミナル、ファイル、Git、プレビューを一つのウィンドウで扱えます。Command centerでは、このコンピューターと接続したマシン上のエージェントセッションを一覧し、質問への応答やセッションへのメッセージ送信ができます。電話から同じCommand centerを開いて応答できると説明されています。

## 目的・背景

- READMEは、エージェントをスクロールバックだけに置かず、プロジェクトの作業環境とともに管理するためのデスクトップアプリと説明しています。エージェント処理はGentle Shellが担い、このアプリはその画面をネイティブに構成します。

## 依存関係

- READMEに記載された構成はRust、GPUI、GPUI Kitです。各エージェントタブは`gentle-shell --mode rpc`を起動し、Pi RPC protocolで通信します。Gentle Shell 4.8未満では、ライブヘルパーのモデル・トークン・コスト表示などに制限があるとREADMEに記載されています。

## 実行条件

- READMEはmacOS、Windows、Linux向けとしています。別マシンのセッションを扱うにはマシンの接続設定が必要です。マシン間のエージェントメッセージ送信はマシンごとのスイッチで有効にする方式で、初期状態ではオフです。Windows上のエージェントは他マシンへ送信できますが、他マシンからの送信は受けられないと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartへのリンクから配布ページまたは導入手順を確認してください。添付README本文には具体的なインストールコマンドや必要なアカウント条件が含まれていないため、ここでは補っていません。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "Hermes Guests"
genre: "agent-framework"
url: "https://github.com/tenuo-ai/hermes-guests"
repo: "tenuo-ai/hermes-guests"
license: "Apache-2.0"
stars: 8
language: "Python"
created: "2026-11-13"
updated: "2026-12-04"
forks: 1
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 10
size_kb: 11009
archived: false
flags: ["unverified"]
risk_notes: "README記載のプレビュー対象は所有者1人・Telegramのプライベートなテキストチャット・Hermes 0.22.6以降。グループチャットと他のメッセージアプリは未対応。ゲストのプロセスとプロフィールは分離されるが、OSサンドボックスではない。機能・セキュリティの説明は作者のREADMEに基づき、独立した動作検証はしていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124352205700346355"]
fetched_at: "2026-12-26T20:27:49.631138+00:00"
---

# Hermes Guests

## 出来ること

- Hermes Agentに複数ユーザーのアクセスを追加し、ゲストごとに会話とメモリを分けて管理する。所有者は共有するツールと権限、期限を確認して承認でき、ゲストの追加要求を承認したり、アクセスを終了したりできる。ツールなしのチャット招待にも対応するとREADMEにある。

## 目的・背景

- Hermes全体を渡さず、家族・友人・チームメンバーに必要な機能だけを共有する目的のプラグイン。READMEは、プロンプト上のルールだけでは回避される可能性があるとして、署名付きの期限付き権限をコードで各ゲストのターンとツール呼び出し時に確認すると説明している。これは作者による設計説明で、独立した安全性評価ではない。

## 依存関係

- Hermes Agent、動作するモデル、Telegram botが必要。READMEでは、Telegram botの許可ユーザーを所有者のTelegramアカウントだけに設定するよう案内している。ゲストのメッセージはTelegramと設定済みモデルに送られ、共有したツールの呼び出し入力はそのツールが利用するサービスに送られる。

## 実行条件

- README記載のプレビュー対象は、所有者1人、Telegramのプライベートなテキストチャット、Hermes 0.22.6以降。グループチャットと他のメッセージアプリは未対応。ゲストの各ターンは専用Hermesプロフィールの別プロセスで動き、ツール呼び出しは127.0.0.1上のサーバーを経由すると説明されている。プロフィールとプロセスは分離されるがOSサンドボックスではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Gatewayを実行する環境で `hermes plugins install hermes-guests --enable --yes-deps` を実行する。ソーススキャンの指摘を確認し、Hermesの案内に従って再読み込みする。Telegramのプライベートチャットで `/guests_setup` を送るか、共有したい内容を依頼する。権限レビューを確認して **Approve** を選び、招待を送り、参加時にアカウントを確認する。

## 変更履歴

- 2026-12-26: 初回登録

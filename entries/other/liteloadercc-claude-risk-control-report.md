---
name: "Claude クライアントのリスク制御・データ送信調査レポート"
genre: "other"
url: "https://github.com/LiteLoaderCC/claude-risk-control-report"
repo: "LiteLoaderCC/claude-risk-control-report"
license: "unknown"
flags: ["unverified"]
risk_notes: "README記載の解析・実機観察・版ごとの確認は作者による報告で、ここでは独立に再検証していません。対象バージョンや調査範囲に依存する記述があり、全ページ・長期利用やサーバー側の動作まで確認したものではありません。READMEの記述言語は簡体字中国語で、機能の対応言語は確認できません。 GitHub APIでライセンスを確認できていません。"
stars: 339
forks: 47
open_issues: 8
size_kb: 2604
language: "WebAssembly"
created: "2026-12-26"
updated: "2026-12-31"
archived: false
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/NFT_Chen/status/2138333202230231462"]
fetched_at: "2026-12-31T17:50:11.006022+00:00"
---

# Claude クライアントのリスク制御・データ送信調査レポート

## 出来ること

- Claude Desktop、Claude Code CLI、Android APKについて、クライアント内のコードや通信経路を調べた技術記録を参照できます。READMEには、データ項目、処理の流れ、対象バージョン、調査範囲と制約が記されています。内容は作者による調査報告です。

## 目的・背景

- 作者は、公式サーバー側コードや完全なアカウントデータを持たず、自身の端末にあるクライアントのPOST要求をたどって、サーバーへ送られる情報を調べたと説明しています。実アカウント情報などは除去したとREADMEに記載されています。

## 依存関係

- READMEに、リポジトリの実行・ビルドに必要な依存関係の記載は確認できません。

## 実行条件

- 実行可能なソフトウェアの使い方ではなく、クライアント解析の調査記録です。READMEが扱う観察結果は特定のClaudeクライアント版に紐づきます。例えば、Umber Finchについては20.3155.1以前の記録と20.3155.2での作者の確認を区別しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「三分钟看完」と各「后续核查」節から、調査対象、作者が確認したデータ送信経路、バージョンごとの変更、対象外とした範囲を確認できます。記載された解析やキャプチャは作者の報告であり、独立検証済みの結果としては扱えません。

## 変更履歴

- 2026-12-31: 初回登録

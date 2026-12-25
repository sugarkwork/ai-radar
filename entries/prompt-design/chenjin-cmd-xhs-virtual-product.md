---
name: "xhs-virtual-product"
genre: "prompt-design"
url: "https://github.com/chenjin-cmd/xhs-virtual-product"
flags: ["unverified"]
risk_notes: "アカウント取得は公開ページの構成やアクセス制限に依存し、取得に失敗する場合がある。取得対象はホームの先頭ページ等に限られ、売上・注文・利益は取得しないと作者は説明している。"
repo: "chenjin-cmd/xhs-virtual-product"
stars: 1078
forks: 139
open_issues: 0
size_kb: 51
language: "Python"
created: "2026-07-19"
updated: "2026-09-30"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Manorgw/status/2136217603303526738"]
fetched_at: "2026-12-25T04:21:06.539166+00:00"
---

# xhs-virtual-product

## 出来ること

- 商品選定、競合分析、資料制作、出品、投稿作成、振り返りを支援する指示とテンプレートを提供する。選定判断表、商品投稿、コメント返信、合規チェック、7日間計画などを含む。

## 目的・背景

- 小紅書で販売するオリジナルデジタル資料の制作手順を、AIツールで再利用できる形にまとめたもの。READMEは著作権侵害、転載、過大広告を避け、最新のプラットフォーム規則を確認するよう求めている。

## 依存関係

- 中核はMarkdownの指示、参考文書、テンプレート。任意のアカウント・投稿取得スクリプトにはPython 3.9以上とcurlが必要とされる。

## 実行条件

- Claude CodeやWorkBuddyでは技能ディレクトリに配置する。Cursor、Codex、Copilotなどでは各ツールのルール・指示ファイルに内容を配置する方式をREADMEが案内している。取得には対象投稿と同一のトークン付きリンクが必要。実データとトークンはGitにコミットしない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、利用するAIツールの指示設定にSKILL.mdと必要なreferences・templatesを配置する。例えば商品選定では、テーマを指定して選定判断表で候補を評価するよう依頼する。

## 変更履歴

- 2026-12-25: 初回登録

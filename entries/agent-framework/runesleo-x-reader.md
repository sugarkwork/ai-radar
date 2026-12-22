---
name: "x-reader"
genre: "agent-framework"
url: "https://github.com/runesleo/x-reader"
repo: "runesleo/x-reader"
license: "MIT"
stars: 1042
language: "Python"
created: "2026-02-22"
updated: "2026-12-15"
forks: 102
open_issues: 4
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 40
size_kb: 1070
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/0xGky/status/2135247713151439026"]
fetched_at: "2026-12-22T21:29:54.944664+00:00"
---

# x-reader

## 出来ること

- X/Twitter、一般Web記事、YouTube、Bilibili、ポッドキャスト、WeChat、Xiaohongshu、Telegram、RSSなどを読み、下流の調査・要約・自動化向けにソース内容を構造化する。取得できた投稿本文と添付メディアなどの証拠状態を分け、不足があれば明示する。

## 目的・背景

- 検索スニペット、投稿キャプション、動画説明を元ソースそのものと取り違えず、回答に必要なソース層を実際に取得できたか明示することを狙う。これらはREADMEに記載された設計意図・機能説明であり、個々の実行環境での独立検証結果ではない。

## 依存関係

- READMEに記載のプラグイン経由のMCPサーバー起動にはuvが必要。READMEはPython 3.10+のバッジを掲示している。機能ごとの追加依存関係は添付READMEの範囲では不明。

## 実行条件

- Agent Skillはnpx skillsで導入する手順が記載されている。ローカルWebプレビューはパッケージをeditable installした後、x-reader-webを起動する例がある。任意のログイン済みページ、Telegram、文字起こし機能にはinstall.mdの追加設定が必要とREADMEにあるが、その詳細は添付READMEに含まれていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Agent Skill導入例: `npx skills add runesleo/x-reader --skill x-reader`。導入後、エージェントにURLを渡して元ソースの読取を依頼する。ローカルWebプレビュー例: `pip install -e .` の後に `x-reader-web --host 127.0.0.1 --port 8787` を実行する。いずれもREADME掲載の手順で、ここでは実機で再実行していない。

## 変更履歴

- 2026-12-22: 初回登録

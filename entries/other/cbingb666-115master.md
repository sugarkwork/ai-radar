---
name: "115Master"
genre: "other"
url: "https://github.com/cbingb666/115master"
flags: ["unverified"]
risk_notes: "投稿にあるMKV・ISO、倍速、画中画は添付READMEでは確認できない。MIT表記に加え、READMEには商用利用禁止・明示的な権限取得の条件が記載されている。"
repo: "cbingb666/115master"
stars: 1124
forks: 18
open_issues: 7
size_kb: 137423
language: "TypeScript"
created: "2025-01-24"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2133545495016645107"]
fetched_at: "2026-12-25T03:58:11.399396+00:00"
---

# 115Master

## 出来ること

- 作者によると、115網盤の原画動画再生、オンライン字幕検索、連続再生、独立したファイル管理画面、離線ダウンロードの登録が可能。macOSでは事前にIINAを導入すると外部再生できる。別パッケージの @115master/mcp を介したAIアシスタントからのファイル検索・離線タスク管理も紹介されている。

## 目的・背景

- 115網盤の動画視聴とファイル管理をブラウザ内で行うためのユーザースクリプト。Webページ上の磁力・電驢リンクから離線タスクを登録する用途にも対応すると作者は説明している。

## 依存関係

- 推奨構成はChrome 130以上とScriptCat。115ブラウザ35以上にも対応し、Tampermonkeyは5.3.3以上。IINA連携にはIINAの事前インストール、MCPサービスにはNode.js 22.19以上が必要。

## 実行条件

- 115網盤のファイル一覧で使用。Chrome 138以上はScriptCat詳細画面でユーザースクリプト実行を許可し、130～137は拡張機能画面でデベロッパーモードを有効にする。READMEは合法的な環境と関連システム所有者の明示的な許可を求め、商用利用を禁止している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ScriptCatをインストールする。2. chrome://extensions/ でバージョンに応じた権限を有効にする。3. https://github.com/cbingb666/115master/releases/latest/download/115master.user.js を開き、インストールを確定する。4. https://115.com/storage/allfiles?cid=0&mode=wangpan を開くか更新し、右下の「进入 Space」を確認する。

## 変更履歴

- 2026-12-25: 初回登録

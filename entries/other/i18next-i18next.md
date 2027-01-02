---
name: "i18next"
genre: "other"
url: "https://github.com/i18next/i18next"
repo: "i18next/i18next"
license: "MIT"
stars: 8678
language: "JavaScript"
created: "2011-12-16"
updated: "2026-12-25"
forks: 714
open_issues: 3
commits_30d: 58
commit_cadence: "daily"
commits_90d: 100
size_kb: 26674
archived: false
flags: ["unverified"]
risk_notes: "投稿抜粋と対象リポジトリの関連は不明。READMEに明記されていない依存関係や利用条件は記載していない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/nagi_aiwatch/status/2138895101825089737"]
fetched_at: "2027-01-02T01:53:11.308074+00:00"
---

# i18next

## 出来ること

- サイトやアプリを多言語化する。言語ごとのルールをReact、Next、Astroなど複数のフレームワークで扱える。翻訳テキストはリポジトリ内のプレーンファイルで管理できる。

## 目的・背景

- READMEでは、サイトやアプリを複数言語で扱うためのオープンソースライブラリと説明されている。

## 依存関係

- README記載の導入方法は `npm install i18next`。Locizeは翻訳管理サービスとして紹介されているが、i18nextはLocizeなしで動作するとREADMEに記載されている。

## 実行条件

- Node.js 22以降。ブラウザーはES2020対応が必要で、READMEにはChrome・Edge 80、Firefox 80、Safari 14が例示されている。TypeScript型はバージョン5、6、7に対応と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install i18next` で導入し、`i18next.init` に言語と翻訳リソースを渡して初期化する。README例では `lng: 'en'` と `resources.en.translation` を設定し、`i18next.t('loaves', { count: 3 })` のように呼び出している。

## 変更履歴

- 2027-01-02: 初回登録

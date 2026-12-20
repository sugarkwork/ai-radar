---
name: "franc"
genre: "other"
url: "https://github.com/wooorm/franc"
repo: "wooorm/franc"
license: "MIT"
stars: 4428
language: "JavaScript"
created: "2014-07-19"
updated: "2024-06-12"
forks: 180
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4613
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134728289944248788"]
fetched_at: "2026-12-20T20:41:14.924175+00:00"
---

# franc

## 出来ること

- テキストから最も可能性の高い言語を判定します。`francAll`は候補言語と距離値の配列を返し、`only`で許可言語、`ignore`で除外言語、`minLength`で最小入力長を指定できます。READMEは短いサンプルでは判定を誤りやすいため、大きな文書を渡すよう説明しています。

## 目的・背景

- 多言語のテキストに対する言語判定ライブラリです。X投稿では、文書検索エンジンを構成した18リポジトリの一つとして紹介されています。検索エンジン全体におけるfrancの具体的な役割や効果は、提示された資料からは確認できません。

## 依存関係

- READMEはパッケージがESM専用であると記載しています。Node.jsではnpmで`franc`をインストールする手順があり、Denoおよびブラウザでは`esm.sh`経由で読み込む例があります。

## 実行条件

- README記載の互換条件は、Node.js 14.14+または16.0+、Deno、現代的なブラウザです。標準の`franc`パッケージは187言語を収録し、`franc-min`は82言語、`franc-all`は414言語を収録すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsでは`npm install franc`を実行し、`import {franc} from 'franc'`で読み込みます。`franc('Alle menslike wesens word vry')`のように文字列を渡すと、READMEの例では`afr`（ISO 639-3コード）が返ります。既定の最小長は10文字で、短い入力を判定するには`minLength`を設定できます。

## 変更履歴

- 2026-12-20: 初回登録

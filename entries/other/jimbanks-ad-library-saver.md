---
name: "Ad Library Saver"
genre: "other"
url: "https://github.com/jimbanks/ad-library-saver"
repo: "jimbanks/ad-library-saver"
license: "MIT"
stars: 1
language: "JavaScript"
created: "2026-11-17"
updated: "2026-11-17"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 18
archived: false
flags: ["unverified"]
risk_notes: "READMEではFacebookのUIが英語以外だと保存されないと説明されています。作者は架空広告3件で各質問をテストしたと記載していますが、実際の広告でのタグ精度はサンプル確認が必要です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124133334456373652"]
fetched_at: "2026-12-26T14:11:05.531286+00:00"
---

# Ad Library Saver

## 出来ること

- Chrome拡張がMeta Ad Libraryで表示された広告を保存し、広告形式・CTA・ファネル段階をJevでタグ付けしてCSVに出力します。保存とCSV出力はTypeSafe APIキーなしで使え、タグ付けにはキーが必要です。

## 目的・背景

- Meta Ad Libraryを閲覧しながら広告情報を収集し、タグと広告情報をまとめて扱うための拡張です。広告の画像、URL、Cookie、閲覧履歴はJevに送らないとREADMEに記載されています。

## 依存関係

- Chrome拡張Manifest V3として動作し、Jevによるタグ付けには利用者自身のTypeSafe APIキーが必要です。

## 実行条件

- Chromeの拡張機能画面でDeveloper modeを有効にし、リポジトリのフォルダをLoad unpackedで読み込みます。READMEによると、広告カードの検出は英語UIの表示テキストに依存するため、Facebookが別言語の場合は保存されません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Chromeで `chrome://extensions` を開き、Developer modeを有効にします。
2. **Load unpacked**から`manifest.json`を含むフォルダを読み込みます。
3. 拡張機能のオプションにTypeSafe APIキーを設定します。保存とCSV出力だけならキーは不要です。
4. Meta Ad Libraryを通常どおり閲覧し、ポップアップの**Export CSV**から出力します。

## 変更履歴

- 2026-12-26: 初回登録

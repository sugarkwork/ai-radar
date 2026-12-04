---
name: "Favicons"
genre: "other"
url: "https://github.com/itgalaxy/favicons"
repo: "itgalaxy/favicons"
license: "MIT"
stars: 1240
language: "TypeScript"
created: "2014-05-16"
updated: "2026-10-15"
forks: 164
open_issues: 42
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 102418
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/e1genqq/status/2126431478204567638"]
fetched_at: "2026-11-29T02:42:01.901785+00:00"
---

# Favicons

## 出来ること

- 画像を入力して、Android、Apple、Windows、Yandex向けアイコン、通常のfavicon、manifest関連ファイル、HTML要素を生成するNode.jsモジュール。アイコン名やHTML、manifestファイルなどの設定情報もプログラムから取得できる。

## 目的・背景

- Google Web Starter KitやCatalyst向けに作られた、faviconと関連ファイルの生成ツール。

## 依存関係

- READMEでは、純粋なJavaScriptでローカル生成し、外部依存関係はないと説明している。

## 実行条件

- READMEではNode.js 14以上でテストしていると説明。NPMで `npm install favicons` として導入する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `import { favicons } from "favicons"` で読み込み、入力画像のパスと設定オブジェクトを用意して `await favicons(source, configuration)` を呼び出す。戻り値の `images`、`files`、`html` を利用する。ファイルとして保存する例では `response.images` と `response.files` の内容を出力先へ書き込む。

## 変更履歴

- 2026-12-04: 初回登録

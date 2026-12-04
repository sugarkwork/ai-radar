---
name: "nanoemoji"
genre: "other"
url: "https://github.com/googlefonts/nanoemoji"
repo: "googlefonts/nanoemoji"
flags: ["unverified"]
risk_notes: "既存フォントへのカラーテーブル追加機能はREADMEで「under active development, doubtless full of bugs」と説明されています。"
stars: 331
forks: 31
open_issues: 63
size_kb: 1241
language: "Python"
created: "2020-04-04"
updated: "2026-11-10"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 8
commit_cadence: "monthly"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/e1genqq/status/2126431478204567638"]
fetched_at: "2026-11-29T02:40:45.057599+00:00"
---

# nanoemoji

## 出来ること

- READMEによると、COLRv1、COLRv0、SVG、sbix、CBDT形式のカラーフォントをビルドできます。既存フォントにカラーテーブルを追加するmaximum_color機能も記載されていますが、READMEでは開発中でバグが多い可能性があるとされています。

## 目的・背景

- SVGなどのグラフィックからカラーフォントを作成するためのツールです。READMEは、COLRv1形式のフォントを作る例を掲載しています。

## 依存関係

- READMEでは、picosvg経由でSkiaに大きく依存すると説明しています。sbixおよびCBDT向けのSVGからPNGへのラスタライズにはresvgを使用します。

## 実行条件

- Python 3.10以上が必要です。任意のQA用画像差分機能を使うには、Chromeが通常の場所にインストールされている必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- venv内で `pip install -e .` を実行し、`nanoemoji --helpfull` でヘルプを確認します。例として、`nanoemoji --color_format glyf_colr_1 $(find ../noto-emoji/svg -name 'emoji_u270d*.svg')` で対象SVGからCOLRv1フォントをビルドします。

## 変更履歴

- 2026-12-04: 初回登録

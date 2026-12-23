---
name: "Pinyin Annotator"
genre: "other"
url: "https://github.com/tjsky/pinyin-annotator"
flags: ["unverified"]
risk_notes: "README記載の精度指標は外部エンジンのベンチマークであり、本ツールの独立実測値ではない。完全オフライン時はオンライン字体やPDF結合ツールの初回読み込みに制約がある。"
repo: "tjsky/pinyin-annotator"
stars: 533
forks: 103
open_issues: 0
size_kb: 21102
language: "HTML"
created: "2026-09-17"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 97
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ruyi3699/status/2135581411117875214"]
fetched_at: "2026-12-23T10:06:42.861134+00:00"
---

# Pinyin Annotator

## 出来ること

- READMEによると、中国語文章に拼音・注音符号などを付け、軽声、一・不の変調、儿化、多音字を調整できる。文字をクリックして読みや分かち方を修正できる。A4プレビュー、印刷・PDF出力、Word向けコピーに対応する。粤語版は粤拼による読みの注記を行い、翻訳は行わない。

## 目的・背景

- 児童向け読物や中国語学習教材に注音を付け、教材の組版と修正を支援する。READMEでは本文の変換をブラウザー内で処理すると説明している。

## 依存関係

- 拼音エンジンに pinyin-pro を使用。繁簡変換には opencc-js、台湾読音には萌典データを使用する。PDF結合は pdf-lib を利用し、初回にオンライン読み込みが必要。

## 実行条件

- ブラウザーでオンライン版を利用するか、ReleasesのZIPを展開して index.html を開く。READMEではローカル版にインストール不要と記載。本機の全フォント一覧取得はデスクトップ版Chrome・Edge限定で、フォントアクセス許可が必要。任意の印氪先生拼音字体は非商用限定。

対応言語: 中国語の普通話・台湾読音による注音、および独立した粤語版。粤語版は翻訳を行わない。（出典: https://github.com/tjsky/pinyin-annotator）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. https://tjsky.github.io/pinyin-annotator/ を開くか、ReleasesからZIPを取得して展開し index.html を開く。
2. 用途に応じて主線版、注音版、粤語版などを選ぶ。
3. 中国語文章を貼り付け、表記方式・字号・間隔を調整する。
4. 易错字を表示して読みを確認し、必要な文字をクリックして修正する。
5. 印刷・PDF出力またはWord向けコピーを選ぶ。

## 変更履歴

- 2026-12-23: 初回登録

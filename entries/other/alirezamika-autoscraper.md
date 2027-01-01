---
name: "AutoScraper"
genre: "other"
url: "https://github.com/alirezamika/autoscraper"
repo: "alirezamika/autoscraper"
license: "MIT"
stars: 8183
language: "Python"
created: "2020-08-31"
updated: "2026-07-29"
forks: 851
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 105
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/bkdgiffug/status/2126058664234450974"]
fetched_at: "2027-01-01T03:09:48.014859+00:00"
---

# AutoScraper

## 出来ること

- URLまたはHTMLと、取得したいサンプル値を渡してHTML要素の取得ルールを学習させ、類似する要素を取り出せます。学習済みオブジェクトを別URLで使う例や、結果の類似取得・完全一致取得、学習モデルの保存と読み込みもREADMEに記載されています。

## 目的・背景

- READMEでは、Webページからテキスト、URL、HTMLタグの値を取得する作業を簡単にする目的と説明されています。

## 依存関係

- READMEはPython 3との互換性を記載し、PyPI、Gitリポジトリ、ソースからのインストール手順を示しています。

## 実行条件

- READMEの例ではPythonからAutoScraperをimportして利用します。URLの代わりにHTMLを渡す方法と、requests向けの任意パラメーターを渡す方法も説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install autoscraper` でインストールします。
2. `from autoscraper import AutoScraper` で読み込みます。
3. 対象URLと取得したい値を `wanted_list` に指定し、`AutoScraper().build(url, wanted_list)` を実行します。
4. 後続のページでは `get_result_similar` または `get_result_exact` を使います。

## 変更履歴

- 2027-01-01: 初回登録

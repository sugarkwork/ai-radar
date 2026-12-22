---
name: "SeleniumBase"
genre: "other"
url: "https://github.com/seleniumbase/SeleniumBase"
repo: "seleniumbase/SeleniumBase"
license: "MIT"
stars: 13343
language: "Python"
created: "2014-03-04"
updated: "2026-12-19"
forks: 1616
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 15710
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135369012028518802"]
fetched_at: "2026-12-22T21:15:04.110298+00:00"
---

# SeleniumBase

## 出来ること

- 公式READMEは、SeleniumBaseをPythonとpytestを用いるブラウザー自動化・テスト用フレームワークと説明し、Webクローリング、テスト、スクレイピング、ステルス機能を挙げている。README掲載例では`sb_cdp.Chrome()`でブラウザーを起動し、`goto`、`type`、`click`、`solve_captcha`、要素アサーション、スクリーンショット保存を呼び出す。READMEはCDP Modeの機能としてボット検出の回避やCAPTCHA処理も説明している。

## 目的・背景

- 公式READMEでは、Pythonによるブラウザー自動化とWeb/UIテストを一つのフレームワークで行う用途として紹介されている。

## 依存関係

- READMEはPythonとpytestを用いるフレームワークと記載している。提示されたREADME部分からは、具体的なバージョンや追加依存条件は確認できない。

## 実行条件

- READMEはpytest向けの例（`test_`で始まる、または`_test.py`／`_tests.py`で終わるファイル）と、通常のPythonで直接実行する例（多くは`raw_`で始まる）を区別している。掲載されたCDP例はChromeを起動するが、OSやバージョン要件は提示されたREADME部分から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載例の流れは、`from seleniumbase import sb_cdp`、`sb = sb_cdp.Chrome()`で起動、`sb.goto(URL)`でページ移動、`type`や`click`で操作、必要に応じて`solve_captcha()`を呼び、`sb.quit()`で終了する。これはREADME上の例であり、ここでは実行検証していない。

## 変更履歴

- 2026-12-22: 初回登録

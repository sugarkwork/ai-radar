---
name: "KLinePlayground"
genre: "finance-quant"
url: "https://github.com/fat7/KLinePlayground"
repo: "fat7/KLinePlayground"
license: "MIT"
stars: 147
language: "Python"
created: "2025-08-31"
updated: "2026-10-12"
forks: 34
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 2496
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はTradingView向けのVWAP・Pine Script日中戦略と公開ソースを主張しているが、対象リポジトリのREADMEはPyWebViewベースのA股K線復盤・模擬取引アプリを説明しており、投稿で述べられたVWAP/Pine Script資料との一致を示していない。 投稿文はTradingView用のVWAP・Pine Script戦略を紹介しているが、対象リポジトリのREADMEはPyWebViewベースのA股K線復盤・模拟交易アプリを説明しており、投稿の戦略やインジケーターとの一致は確認できない。READMEの記載を超える効果や動作は未確認。READMEは商用利用について作者への連絡を案内しているが、具体的な条件は不明。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_zheergen/status/2131991557729652827"]
fetched_at: "2026-12-27T03:48:56.558465+00:00"
---

# KLinePlayground

## 出来ること

- READMEによると、A股のK線復盤と模擬取引の訓練に使うデスクトップアプリ。過去の行情データを使った指定・ランダム選択の訓練、指標表示、売買コストやT+1ルールのシミュレーション、訓練後のレポートに対応すると説明されている。AIによる戦略実行や復盤点评もREADMEに記載がある。

## 目的・背景

- 作者は、実際の履歴行情を用いた模擬取引で、利用者が相場観・戦略・判断を訓練するためのローカルアプリとして説明している。これらはREADME上の説明であり、効果の独立検証はない。

## 依存関係

- READMEに記載された技術要素は、PyWebView、Flask、Lightweight Charts、Pandas、NumPy、Akshare、SQLite。AI連携はOpenAI APIまたはローカルAPIブリッジと記載されている。

## 実行条件

- README記載の手順は、`pip install -r requirements.txt` の後、デスクトップ版なら `python webview_app/main_pywebview.py` を実行する。AI介入テスターは `python ai_assistant_tester.py`、Web/CLI版は `python main_enhanced.py`。OS別の追加条件や各依存のバージョンはREADMEの提示内容から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得する。2. `pip install -r requirements.txt` を実行する。3. デスクトップ版は `python webview_app/main_pywebview.py` で起動する。

## 変更履歴

- 2026-12-27: 初回登録

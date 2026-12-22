---
name: "Staggered-Combination MIDAS"
genre: "finance-quant"
url: "https://github.com/bank-of-england/nowcast-midas"
repo: "bank-of-england/nowcast-midas"
license: "MIT"
stars: 3
language: "Python"
created: "2026-07-23"
updated: "2026-12-15"
forks: 3
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 772
archived: false
flags: ["unverified"]
risk_notes: "READMEは本実装をexperimentalと説明しています。予測精度や実運用での有効性はREADMEから確認できません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:49:53.115532+00:00"
---

# Staggered-Combination MIDAS

## 出来ること

- 四半期の予測対象（GDPなど）を月次指標からナウキャスト・短期予測するための混合頻度MIDAS回帰と予測コンビネーションを提供します。READMEは、Almon、指数Almon、Beta、unrestrictedのラグ多項式、四半期OLS、複数ホライズン予測、外れ値ダミー、各種ウェイトによるコンビネーションを機能として挙げています。予測精度はREADMEでは示されていません。

## 目的・背景

- Moreira (2025) の手法に基づく実験的なPython実装とREADMEに記載されています。

## 依存関係

- READMEには実行依存パッケージの一覧はありません。開発・テスト・ドキュメント用には`pip install -e ".[dev]"`、リアルタイム（ビンテージ）分析用には`pip install -e ".[realtime]"`の追加インストール手順が示されています。

## 実行条件

- Python 3.10以上。READMEは通常のインストールとして`pip install nowcast-midas`を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install nowcast-midas`でインストールし、READMEのQuick start例に沿って`MidasSpec`、`OLSSpec`、`ComboSpec`を設定します。`MidasCombo(combo_specs=final, horizons=3)`を作成し、`model.fit(target=target_df, regressors=regressors_df)`の後に`model.forecast()`を呼び出します。READMEの例はシミュレーションデータを使います。

## 変更履歴

- 2026-12-22: 初回登録

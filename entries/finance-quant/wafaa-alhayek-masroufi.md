---
name: "Masroufi"
genre: "finance-quant"
url: "https://github.com/wafaa-alhayek/masroufi"
flags: ["unverified"]
risk_notes: "Phase A。Jevのアラビア語処理性能は作者も未測定と明記。投稿の「九成流水自动归类」はREADMEで裏付けを確認できないため掲載しない。実用・再現性は未検証。unverified。"
repo: "wafaa-alhayek/masroufi"
stars: 0
forks: 0
open_issues: 4
size_kb: 1204
language: "Python"
created: "2026-09-23"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 21
commits_90d: 52
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2133917926897897473"]
fetched_at: "2026-12-23T11:52:25.518109+00:00"
---

# Masroufi

## 出来ること

- 銀行明細の取り込み、支出分類、低信頼度の項目の確認、繰り返し支出の検出を行う。作者によれば、Jevは分類などの判断を担当し、パターン検出は算術処理で行う。確認済みの店舗分類はモデルで上書きしない。

## 目的・背景

- ガザの家庭で入手できる銀行明細と備考欄を中心に設計された家計管理アプリ。明細がなくても手入力できる。翻訳は任意で、既定では無効。

## 依存関係

- Python環境とrequirements.txt記載の依存パッケージを使用する。Jev利用時はTYPESAFE_API_KEYが必要。任意の翻訳にはOPENROUTER_API_KEYを使用する。既定のmockバックエンドはAPIキー不要。

## 実行条件

- READMEの手順は仮想環境を作成し、依存関係をインストールして.envを配置し、Uvicornを起動する構成。既定のmockはネットワーク呼び出しを行わないと作者は説明している。実際の銀行明細をコミットしないこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `python -m venv .venv`
2. Windowsでは `.venv\Scripts\activate`
3. `pip install -r requirements.txt`
4. `copy .env.example .env`
5. `uvicorn app.main:app --reload`
6. `POST /api/import` のフォームから `data/sample_statement.csv` を取り込む。
Jevを使用する場合は `CLASSIFIER_BACKEND=jev` と `TYPESAFE_API_KEY` を設定する。テスト手順は `pytest`。

## 変更履歴

- 2026-12-23: 初回登録

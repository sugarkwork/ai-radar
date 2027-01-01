---
name: "Jev-Trades"
genre: "finance-quant"
url: "https://github.com/zadescoxp/Jev-Trades"
repo: "zadescoxp/Jev-Trades"
license: "Apache-2.0"
stars: 93
language: "Python"
created: "2026-09-17"
updated: "2026-09-25"
forks: 33
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 12083
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はJevを使う取引エージェントと説明するが、対象リポジトリのREADMEは自律判断エンジンをTypeSafeとして記載している。README上の既定モードはペーパートレード。 投稿の「Jev」利用とREADMEの「TypeSafe」利用は一致しない。READMEではデフォルトはペーパートレードで、実資金取引は既定の動作として確認できない。README記載の機能や効果は独立した実機検証ではない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/thegreatest_sv/status/2126020914869334173"]
fetched_at: "2027-01-01T01:53:57.524486+00:00"
---

# Jev-Trades

## 出来ること

- READMEによると、Yahoo Finance由来の市場データをストリーミングし、複数時間足のテクニカル指標を計算する。TypeSafeの判断を使う自律取引機能と、手動売買画面を備える。既定モードはSQLiteを使ったペーパートレード。

## 目的・背景

- 市場データ、指標、エージェント判断、ペーパートレードのポートフォリオをダッシュボードで扱う構成としてREADMEに説明されている。投稿はJevを使う取引エージェントと紹介しているが、READMEが記載する判断エンジンはTypeSafe。

## 依存関係

- README記載: Node.js 20以上、Python 3.12推奨、TypeSafe APIキー。セットアップではPython依存関係を`pipeline/requirements.txt`からインストールし、`npm install`を実行する。

## 実行条件

- READMEの既定モードはペーパートレードで、実資金や取引所キーは不要とされる。市場データを扱うPythonサービスとNext.jsダッシュボードを起動する。READMEは、Vercel単体では常時稼働するPythonサービスをホストできないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: リポジトリルートで`.venv`を使い`pipeline/requirements.txt`をインストールし、`npm install`を実行する。`pipeline/.env`にTypeSafe APIキーを設定し、Pythonサービスを`pipeline/data_collector.py`から起動、別端末で`npm run dev`を実行する。ダッシュボードで資金、ポジション上限、リスクプロファイルを設定してポートフォリオを適用し、対象資産の取引を開始する。

## 変更履歴

- 2027-01-01: 初回登録

---
name: "Decision model cookbook"
genre: "other"
url: "https://github.com/cobusgreyling/decision-model-cookbook"
repo: "cobusgreyling/decision-model-cookbook"
license: "MIT"
stars: 4
language: "Python"
created: "2026-11-25"
updated: "2026-11-25"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 95
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "READMEは10件の記録を「desk check」とし、「not a benchmark」と明記している。掲載された10/10の結果を一般的な精度や性能の証明として扱わないこと。 一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2126307733473206348"]
fetched_at: "2027-01-02T03:33:31.044695+00:00"
---

# Decision model cookbook

## 出来ること

- decision modelに複数の質問をまとめて送り、選択肢の確率やスコアを受け取って、コード側のゲートで対応を振り分ける例を確認できる。READMEの例では、jailbreak判定を最初に行い、複合依頼を分割し、対象外なら終了、選択肢の確信度が閾値未満なら人手確認、それ以外は担当チームへ送る。

## 目的・背景

- モデルに最終アクションを決めさせず、モデルが採点した選択肢をコードのルールで処理する構成を示す。READMEの記録は10件のdesk checkであり、ベンチマークではない。

## 依存関係

- READMEには、Python 3.11以上で追加インストール不要とある。TypeSafe Jevまたは同じリクエスト本文を受け付けるローカルllama.cppサーバーを利用する例が記載されている。

## 実行条件

- リポジトリのルートで `python3 -m cookbook` を実行する。APIキーは `TYPESAFE_API_KEY`、`JEV_API_KEY`、`~/.config/typesafe/api_key`、`~/.typesafe/api_key` の順に読み込まれる。ローカルサーバーでは `DECISION_BASE_URL` を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.11以上の環境でリポジトリのルートへ移動する。
2. TypeSafe Jev用のAPIキーを環境変数またはREADME記載の設定ファイルに用意する。
3. `python3 -m cookbook` を実行する。
4. `cookbook/desk.py` の閾値や判定順を確認・調整する。READMEでは、jailbreak 0.80以上をblock、複合依頼0.70以上をsplit、fits 0.55未満をclose、チーム確率0.70未満または未定義チームをreviewとする例を示している。

## 変更履歴

- 2027-01-02: 初回登録

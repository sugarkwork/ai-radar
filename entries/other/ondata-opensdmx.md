---
name: "opensdmx"
genre: "other"
url: "https://github.com/ondata/opensdmx"
repo: "ondata/opensdmx"
license: "MIT"
stars: 59
language: "Python"
created: "2026-02-26"
updated: "2026-12-21"
forks: 7
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 51438
archived: false
flags: ["unverified"]
risk_notes: "READMEでは実験的なツールと説明されている。README記載の機能・例の実機での再現性は独立確認していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:47:20.854973+00:00"
---

# opensdmx

## 出来ること

- READMEによると、SDMX 2.1 REST APIを使うPython CLI／ライブラリで、Eurostatを既定の提供元とし、ISTAT、OECD、ECB、World Bankなどにも対応する。データセット検索、情報・制約値の確認、観測値の取得、ラベル付与、クエリ保存と再実行、プロットのコマンド例が掲載されている。

## 目的・背景

- READMEは、LLMに数値を生成させる代わりに、AIが構造化されたAPIクエリを作り、opensdmxが公開値を取得する使い方を説明している。これはREADMEに記載された設計意図であり、独立した評価結果ではない。

## 依存関係

- 通常のCLI／ライブラリ利用ではREADMEにuv tool install opensdmx、uv add opensdmx、pip install opensdmxの手順がある。semantic searchには追加でOllama Python client、ローカルOllamaサーバー、初回のインデックス作成が必要と記載されている。

## 実行条件

- READMEのAgent quickstartはPython 3.12以上とuvを前提確認項目として挙げている。通常の統計検索はインストールのみで使えるとREADMEに記載。semantic searchの追加条件は「依存関係」節に記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：1) `uv tool install opensdmx` でCLIを導入。2) `opensdmx search "unemployment"` で検索。3) `opensdmx info UNE_RT_M` でデータセット情報を確認。4) `opensdmx constraints UNE_RT_M geo` で対象データセットの有効な地域コードを確認。5) 例として `opensdmx get UNE_RT_M --freq M --geo IT --sex T --out data.csv` で取得する。READMEは一般的なSDMX codelistの値が対象データセットに存在するとは限らず、制約値を先に確認するよう案内している。

## 変更履歴

- 2026-12-22: 初回登録

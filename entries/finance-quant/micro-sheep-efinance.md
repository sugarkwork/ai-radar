---
name: "efinance"
genre: "finance-quant"
url: "https://github.com/Micro-sheep/efinance"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHubの測定済みライセンス表示はMITだが、READMEは商用利用を禁止している。適用される利用条件は確定できない。 READMEは学習・交流目的に限定し商用利用を禁止している。GitHubのMIT表示と利用制限の整合性は未確定。商用利用の可否は要確認。掲載例の現在の動作やデータの正確性は未確認。"
repo: "Micro-sheep/efinance"
stars: 4214
forks: 764
open_issues: 150
size_kb: 602
language: "Python"
created: "2021-02-25"
updated: "2026-07-17"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/linlin454136/status/2133520906953855162"]
fetched_at: "2026-12-25T07:10:48.238185+00:00"
---

# efinance

## 出来ること

- READMEでは株式・基金・先物のデータ取得を説明している。株価履歴取得の例にはA株、米国株、ETF、5分足があり、株式名による指定例もある。

## 目的・背景

- 個人の取引システム向けに金融データを取得するPythonライブラリとして紹介されている。READMEは学習・交流目的に限定している。

## 依存関係

- Pythonとpipによる導入例がある。Dockerでの導入手順も掲載されている。個別のPythonパッケージ依存関係は添付READMEでは確認できない。

## 実行条件

- READMEのバッジはPython 3.6以上を表示する。限流や接続タイムアウトなどのネットワークエラーが起こり得ると作者は記載している。OSごとの対応条件は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い `pip install efinance` で導入する。Pythonで `import efinance as ef` を実行し、`ef.stock.get_quote_history('600519')` で株価履歴を取得する。5分足の例では `klt=5` を指定する。

## 変更履歴

- 2026-12-25: 初回登録

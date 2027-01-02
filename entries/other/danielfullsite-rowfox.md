---
name: "Rowfox"
genre: "other"
url: "https://github.com/danielfullsite/rowfox"
repo: "danielfullsite/rowfox"
license: "MIT"
stars: 1
language: "Python"
created: "2027-01-01"
updated: "2027-01-02"
forks: 1
open_issues: 0
commits_30d: 68
commit_cadence: "daily"
commits_90d: 68
size_kb: 3964
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・ベンチマークは作者の説明で、独立した実機検証は未確認。README本文は提示された範囲まで確認。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/itsRyanWm/status/2139149548085740022"]
fetched_at: "2027-01-02T00:48:22.214246+00:00"
---

# Rowfox

## 出来ること

- CSV、TSV、JSON、Excelなどのエクスポートを、明示したIDで元ファイルと照合する手順がREADMEにある。行順の違いを許容し、キーの欠落・追加・値の変更を検出する例を掲載。READMEは、CSV・TSV・JSONには実行時依存なし、XLSX対応は任意と説明している。

## 目的・背景

- AIが生成したファイルを、元データとID単位で照合するツールとして紹介されている。

## 依存関係

- READMEでは、導入例にuvを使用し、CSV・TSV・JSONの実行時依存はゼロと説明。Python CLIはPython 3.10以上。XLSX機能の追加依存関係の詳細は提示範囲では確認できない。

## 実行条件

- README記載のCLI実行条件はPython 3.10以上。APIキー不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`uvx rowfox==0.7.8 demo`でデモを実行する。リポジトリを取得済みの環境では、`python -m rowfox compare examples/swap/source.csv examples/swap/export.csv --key id --numeric amount`でIDと数値列を指定して比較する。

## 変更履歴

- 2027-01-02: 初回登録

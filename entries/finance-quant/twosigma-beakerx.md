---
name: "BeakerX"
genre: "finance-quant"
url: "https://github.com/twosigma/beakerx"
repo: "twosigma/beakerx"
license: "Apache-2.0"
stars: 2910
language: "Jupyter Notebook"
created: "2013-12-03"
updated: "2023-12-04"
forks: 381
open_issues: 355
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 121439
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載されたJupyter Notebook/Labの対応版は古く、現在の環境での実用性や再現性は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hol_0x_/status/2137114105722880302"]
fetched_at: "2026-12-27T10:46:06.173447+00:00"
---

# BeakerX

## 出来ること

- Jupyter NotebookおよびJupyter Lab向けのJVMカーネルと対話型ウィジェット集。READMEはプロット、テーブル表示、PythonからJavaScript/D3への自動変換などを挙げている。プロットには全オプションパッケージ、自動変換にはbeakerx_kernel_autotranslation、対話型テーブルにはbeakerx_tabledisplayが必要と記載。

## 目的・背景

- Two Sigma Open SourceによるBeaker Notebookの後継。READMEによると、2.xでは利用者が必要なモジュールを選んで導入できる構成に変更された。

## 依存関係

- READMEの導入例ではcondaのbeakerxチャンネルを使用。Jupyter Lab 1.2/2.xへの拡張導入例は、yarn・Node.js・npmの事前導入と、conda-forgeから該当するJupyter Lab版の導入を示している。機能別の追加パッケージはREADME記載の通り。

## 実行条件

- README記載の対象はJupyter NotebookおよびJupyter Lab 1.2.x/2.x。Jupyter Lab 1.2または2.xに拡張を入れる手順例がある。現在のJupyter環境との互換性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 全カーネルを入れる場合は `conda install -c beakerx beakerx_all`。一部だけ使う場合はREADME記載の `beakerx_kernel_groovy`、`beakerx_kernel_java`、`beakerx_kernel_scala`、`beakerx_kernel_sql`、`beakerx_kernel_clojure`、`beakerx_kernel_kotlin` から選んで導入し、必要に応じて `beakerx_kernel_autotranslation`、`beakerx_tabledisplay`、`beakerx_widgets` を追加する。

## 変更履歴

- 2026-12-27: 初回登録

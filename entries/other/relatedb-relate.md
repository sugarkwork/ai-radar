---
name: "Relate"
genre: "other"
url: "https://github.com/relatedb/relate"
repo: "relatedb/relate"
license: "Apache-2.0"
stars: 1003
language: "Rust"
created: "2026-11-04"
updated: "2026-12-31"
forks: 85
open_issues: 71
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 57962
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・対応環境・導入方法はプロジェクト自身の説明であり、独立した実機検証は行っていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/RoundtableSpace/status/2130350444081795117"]
fetched_at: "2027-01-02T02:36:25.113898+00:00"
---

# Relate

## 出来ること

- READMEによると、RelateはRust製の組み込み型インメモリ・プロパティグラフエンジンで、CLI、Python、Node.js、ブラウザー向けWASM、Rust crate、任意の単一プロセスサーバーから利用できる。Cypherでグラフを照会・更新し、ベクトル検索、全文検索とのハイブリッド検索、地理空間ポイント処理、Markdownノートをグラフとして扱う機能を掲げる。保存先は単一の`.rl`ファイル、Markdownフォルダー、またはメモリー上。これらはREADMEの説明であり、独立実測ではない。

## 目的・背景

- READMEは、サーバーや別インフラを運用せず、アプリやエージェント内に埋め込めるグラフデータベースとして説明している。一方、制約としてワーキングセットがメモリーに収まること、ストアごとにグラフが1つであること、プロセスごとに単一ユーザーまたはエージェントであることを挙げ、大規模データウェアハウス、分析エンジン、マルチテナントサーバー用途ではないとしている。

## 依存関係

- READMEに記載された利用経路は、CLI、PythonのPyO3ネイティブ拡張、Node.jsのプラットフォーム別ネイティブライブラリー、ブラウザーWASM、Rust crate、および任意のサーバー。Node.jsパッケージはNode 18以上と記載されている。各言語経路の追加依存関係の全容は、添付READMEだけでは確認できない。

## 実行条件

- READMEではmacOS/Linux向けシェルインストーラーとWindows PowerShell向けインストーラーを案内し、Python、npm、Rust、直接ダウンロードなどの別手段も示している。Pythonはインプロセスで実行し、Node.jsは18以上。保存データのワーキングセットはメモリーに収まる必要があり、1ストア1グラフ、1プロセス1ユーザーまたはエージェントという制約が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、インストール後に `relate "RETURN 1 + 2 AS sum"` を実行してCLIからクエリーできる。保存する場合は `relate -d ./friends "CREATE (:Person {name: 'Alice'})"` のようにストアを指定し、続けて `relate --json -d ./friends "MATCH (p:Person) RETURN p.name"` のように照会する。

## 変更履歴

- 2027-01-02: 初回登録

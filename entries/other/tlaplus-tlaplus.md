---
name: "TLA⁺ Tools"
genre: "other"
url: "https://github.com/tlaplus/tlaplus"
repo: "tlaplus/tlaplus"
license: "MIT"
stars: 3587
language: "Java"
created: "2016-02-02"
updated: "2026-12-31"
forks: 324
open_issues: 269
commits_30d: 40
commit_cadence: "daily"
commits_90d: 100
size_kb: 156198
archived: false
flags: ["unverified"]
risk_notes: "Toolbox GUIは現在メンテナンスされていない。TLA⁺を安全性が重要なシステムで使用する事例があるとの記述はあるが、この候補資料だけでは個別の検証結果や実用上の効果は確認していない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138724231231758337"]
fetched_at: "2027-01-01T01:57:45.523519+00:00"
---

# TLA⁺ Tools

## 出来ること

- TLA⁺ CLIツール群を収録。READMEでは、TLA⁺パーサー（SANY）、モデルチェッカー（TLC）、REPL、PlusCalからTLA⁺への変換器、TLA⁺からLaTeXへの変換器、構文木のXMLエクスポーターを案内している。EclipseベースのToolbox IDEも含む。

## 目的・背景

- TLA⁺ Foundationが開発を管理するTLA⁺ツールの公式リポジトリ。投稿者はTLA⁺を、複雑なシステムを本番投入前に仕様化してモデル検査する選択肢として挙げている。

## 依存関係

- CLIツールの実行にはJava 11以上が必要。

## 実行条件

- リリースから `tla2tools.jar` を取得し、Java 11以上で実行する。READMEはCLASSPATHにjarを追加して各ツールを起動する例を掲載し、`java -jar tla2tools.jar` はTLCの起動と同等としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから `tla2tools.jar` を取得する。
2. Java 11以上の環境でCLASSPATHにjarを追加する。
3. `java tlc2.TLC -help` などを実行して使うツールを選ぶ。

## 変更履歴

- 2027-01-01: 初回登録

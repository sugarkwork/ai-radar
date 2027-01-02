---
name: "Truss"
genre: "other"
url: "https://github.com/finiteloop/truss"
repo: "finiteloop/truss"
license: "Apache-2.0"
stars: 969
language: "Rust"
created: "2026-11-30"
updated: "2026-12-04"
forks: 64
open_issues: 2
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 22
size_kb: 8831
archived: false
flags: ["unverified"]
risk_notes: "READMEはTrussをprototypeと説明しています。記載された検証方式の実用性・再現性は独立に確認していません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Ryrenz/status/2130105839167983769"]
fetched_at: "2027-01-02T06:35:22.225587+00:00"
---

# Truss

## 出来ること

- READMEでは、契約にデータ構造・関数と検証対象の振る舞いを記し、providerが実装と適合証明を提供する仕組みを説明しています。例では`ReplaceElement`契約と実装を定義し、`truss proof update`で適合証明を生成してから、パッケージ依存関係とproviderを指定します。READMEは、コンパイラが契約・証明を使って検証し、ネイティブ実行ファイルを出力できると説明しています。

## 目的・背景

- READMEによると、TrussはAIエージェントが作成するソフトウェアを想定し、人間による編集のしやすさより検証可能性、正しさ、性能を重視するプログラミング言語です。作者はプロトタイプと位置付け、将来のソフトウェア開発基盤について議論を始める意図を述べています。これらはREADMEに記載された設計意図・説明であり、独立した性能評価ではありません。

## 依存関係

- README本文で確認できる依存関係の導入例は、`package.truss`にパッケージ依存とproviderのbindingを記載する方法です。ツールチェーンの外部依存関係一覧は、提供されたREADME本文から確認できません。

## 実行条件

- READMEはソースからTrussをインストールして利用するよう案内し、`truss`コマンドの`lock`、`fetch`、`proof`、`check`、`build`、`run`などを説明しています。対応OS、具体的なビルド依存関係、最低要件は提供されたREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの例に沿って契約とprovider実装を作成します。2. providerディレクトリで`truss proof update`を実行し、`package.proof`を生成します。3. 利用側パッケージに`requires`と`bind`を記述します。4. 初回プログラムのビルド・実行はREADMEが案内するgetting-started章を参照します。README上の手順であり、ここでは実行確認していません。

## 変更履歴

- 2027-01-02: 初回登録

---
name: "Livegrep"
genre: "other"
url: "https://github.com/livegrep/livegrep"
repo: "livegrep/livegrep"
license: "unknown"
stars: 2246
language: "C++"
created: "2013-02-10"
updated: "2026-12-20"
forks: 205
open_issues: 62
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 8930
archived: false
flags: ["unverified"]
risk_notes: "READMEはライセンスの詳細をCOPYINGに案内していますが、その内容は今回の確認資料に含まれていないため、ライセンス条件は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137678731325882860"]
fetched_at: "2027-01-01T17:39:00.341234+00:00"
---

# Livegrep

## 出来ること

- 公式READMEによると、Livegrepはソースリポジトリをインデックス化し、正規表現で対話的に検索するツールです。`codesearch`がソースコードを読み込み、インデックスを維持して検索を処理し、`livegrep`のWebインターフェースは`codesearch`へTCP接続します。インデックスファイルを保存・再利用でき、GitHubリポジトリを取得して索引化する補助ツールと、インデックス対象のソースファイルをWeb画面内で閲覧する機能も記載されています。

## 目的・背景

- READMEでは、Google Code Searchに一部着想を得た、ギガバイト規模のソースリポジトリ向け対話型正規表現検索ツールと説明されています。インデックス生成後はインデックスを使って動作し、元のGitリポジトリへ継続してアクセスする必要はないとしています。

## 依存関係

- ビルドにはBazelが必要で、`.bazelversion`に合う版を使うよう案内されています。Bazeliskを使うと適切な版を自動取得できます。依存関係はBazel経由で同梱または取得され、比較的新しいC++コンパイラが必要とREADMEにあります。初回ビルドでは依存物を約100MBダウンロードすると記載されています。

## 実行条件

- READMEのサンプル構成では、検索バックエンド`codesearch`とWebインターフェース`livegrep`を別々に起動します。既定では`codesearch`はローカルの9999番ポート、Web側はHTTPの8910番ポートを使います。正規表現エンジンはGoogle RE2で、その対応構文を引き継ぐと記載されています。インデックスファイルのサイズは通常、索引化したテキストの3〜5倍程度とされ、メモリマップでRAMを超えるファイルも扱える一方、全体をメモリに載せると性能が向上し、高速SSDが推奨されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの`.bazelversion`に合うBazelを用意します。Bazeliskを使う場合は適切な版が自動取得されます。
2. リポジトリで`bazel build //...`を実行します。
3. サンプル設定を使い、1つ目の端末で`bazel-bin/src/tools/codesearch -grpc localhost:9999 doc/examples/livegrep/index.json`を起動します。
4. 2つ目の端末で`bazel-bin/cmd/livegrep/livegrep_/livegrep`を起動し、ブラウザで8910番ポートへアクセスします。

READMEにはインデックスファイルの生成・読み込み、GitHubリポジトリの索引化、ローカルファイル閲覧を有効にする設定例もあります。上記コマンドはREADMEのサンプル手順であり、ここでは実行確認していません。

## 変更履歴

- 2027-01-01: 初回登録

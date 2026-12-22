---
name: "Tokei"
genre: "other"
url: "https://github.com/XAMPPRocky/tokei"
repo: "XAMPPRocky/tokei"
license: "unknown"
stars: 15246
language: "Rust"
created: "2015-05-26"
updated: "2026-09-06"
forks: 743
open_issues: 272
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2906
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135399966239604831"]
fetched_at: "2026-12-22T20:41:52.565801+00:00"
---

# Tokei

## 出来ること

- 公式READMEによると、ソースコードのファイル数と行数を集計し、言語ごとにコード・コメント・空行を表示する。複数のディレクトリを一度に指定でき、個別ファイルの統計、JSON・YAML・CBOR形式の出力にも対応する。READMEは150以上の言語をサポートすると説明している。

## 目的・背景

- コードベースの規模や言語別の構成を把握するための統計ツール。投稿者は、大規模プロジェクトでファイル数・キーワード数・コード行数を短時間で処理できるとして、Muse向けの性能向上ツール群の一つに挙げている。数値と効果は投稿者の説明で、独立検証されていない。

## 依存関係

- ソースからビルドする場合、公式READMEは最新の安定版Rustコンパイラが必要と記載。パッケージマネージャーまたはリリース済みバイナリで導入する方法も記載されている。

## 実行条件

- 公式READMEはmacOS、Linux、Windowsで利用可能と記載。出力形式のシリアライズ機能はビルド時のfeature設定に依存し、JSON・YAML・CBORの利用には対応featureを有効にして再インストールする手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの基本例は `tokei ./foo`。複数ディレクトリは `tokei ./foo ./bar ./baz` と指定する。既定で `.gitignore` と `.ignore` を尊重し、追加除外は `--exclude`、個別ファイルの統計は `--files`、JSON出力は `--output json` を使う。

## 変更履歴

- 2026-12-22: 初回登録

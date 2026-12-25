---
name: "Typesense"
genre: "rag"
url: "https://github.com/typesense/typesense"
flags: ["unverified"]
risk_notes: "性能値は作者によるベンチマーク。日本語対応の範囲は添付READMEでは不明。"
repo: "typesense/typesense"
stars: 27289
forks: 1062
open_issues: 945
size_kb: 15088
language: "C++"
created: "2017-01-18"
updated: "2026-12-14"
archived: false
license: "GPL-3.0"
commits_30d: 2
commits_90d: 98
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136154185389244477"]
fetched_at: "2026-12-25T05:30:55.205532+00:00"
---

# Typesense

## 出来ること

- 誤字を許容する検索、絞り込み、並べ替え、複数コレクション検索、地理検索、ベクトル検索を提供する。READMEでは埋め込みを利用したハイブリッド検索と、登録データに基づく会話型検索も説明している。

## 目的・背景

- 製品に検索機能を組み込むための検索エンジン。キーワード検索と意味検索を組み合わせる用途にも対応すると作者は説明している。

## 依存関係

- READMEによると単一バイナリで動作し、ランタイム依存関係はない。外部の埋め込みモデルやAPIを利用する場合の条件は添付READMEでは不明。

## 実行条件

- 配布バイナリの対象としてLinux（x86_64、arm64）とMac（x86_64）が記載されている。必要なメモリ量はデータセットに依存し、READMEには作者による計測例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallから公式バイナリ配布ページを開き、対象OS・アーキテクチャのパッケージを選ぶ。続いてREADMEのQuick StartまたはStep-by-step Walk-throughを参照する。添付範囲では起動コマンドの詳細は確認できない。

## 変更履歴

- 2026-12-25: 初回登録

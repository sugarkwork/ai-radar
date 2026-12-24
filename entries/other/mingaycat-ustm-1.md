---
name: "USTM-1 — Ultra Small Tsundere Model v1"
genre: "other"
url: "https://github.com/Mingaycat/USTM-1"
repo: "Mingaycat/USTM-1"
license: "Apache-2.0"
language: "C"
archived: false
flags: ["unverified"]
risk_notes: "パラメータ数、メモリ使用量、速度、電卓上での動作、PyTorchとの一致などはREADMEにあるプロジェクト側の報告で、独立した実測としては確認していません。READMEに記載のない対応言語や、他の環境での互換性は不明です。"
stars: 26
forks: 2
open_issues: 1
size_kb: 1606
created: "2026-12-22"
updated: "2026-12-22"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/crazyMLguy/status/2135881358102941950"]
fetched_at: "2026-12-24T02:24:17.127053+00:00"
---

# USTM-1 — Ultra Small Tsundere Model v1

## 出来ること

- 公式READMEは、USTM-1を155,472パラメータの英語会話用チャットボットと説明しています。会話サンプルも掲載されています。READMEには、事実・数学・コーディング向けではなく、英語の軽い会話に特化した実験モデルとあります。

## 目的・背景

- プロジェクトは、ネイティブMXFP4の小型モデルをCasio fx-9750GIII上で動かすことを目標として説明しています。READMEによると、モデルとトークナイザーは98.25 KiB、電卓アドインは146.11 KiBです。

## 依存関係

- PCでPyTorch参照実装を動かす手順は、リポジトリをcloneし、requirements.txtから依存関係をインストールしてchat.pyを実行するものです。電卓向けソースビルドにはfxsdk、gint 2.11以降、sh-elf-gccが必要とREADMEに記載されています。

## 実行条件

- READMEで公式にサポートされるネイティブMXFP4実行環境はCasio fx-9750GIIIアドインです。PCではPyTorchの参照実装を実行できます。ほかの組み込み・デスクトップ環境は、独自ランタイムを構築する方法が説明されていますが、公式サポート対象とはされていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PC: `git clone https://github.com/Mingaycat/USTM-1.git`、`cd USTM-1`、`pip install -r requirements.txt`、`python chat.py` の順に実行します。決定的な出力には `python chat.py --greedy`、単発の入力には `python chat.py --prompt "Hey!"` を使うとREADMEにあります。

Casio fx-9750GIII: 電卓をUSB Flashモードで接続し、Hugging Face配布の `TSUNCHAT.g1a` をドライブ直下にコピーして取り外し、Main Menuから `TSUNCHAT` を開きます。ソースからビルドする場合は `calculator` ディレクトリで `fxsdk build-fx` を実行します。これらはREADME記載の手順で、独立した動作確認はしていません。

## 変更履歴

- 2026-12-24: 初回登録

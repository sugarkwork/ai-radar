---
name: "EchoBench"
genre: "eval"
url: "https://github.com/CommonCapital/EchoBench"
repo: "CommonCapital/EchoBench"
stars: 5
forks: 1
open_issues: 0
size_kb: 321
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2137887095666679965"]
fetched_at: "2026-12-29T23:54:30.014011+00:00"
---

# EchoBench

## 出来ること

- フーリエ特徴と時域ニューラル特徴を、それぞれハッシュ検索とQdrantによるベクトル検索に組み合わせた4方式で比較できる。音声クリップを手元の参照音源と照合するコマンドも用意されている。READMEの合成音源実験では既知クエリ20件中、フーリエ＋ハッシュとニューラル＋Qdrantは各20件、ニューラル＋ハッシュは17件を正しく識別したと報告している。検索時間には特徴抽出とデコードが含まれず、実環境での性能やメモリ削減量を示すものではない。

## 目的・背景

- フーリエ変換を使う古典的な音声指紋と、波形から学習する10,784パラメータのエンコーダーを、検索方式と組み合わせて比較する研究用拡張。学習・評価とも同じ手続き的生成器による合成音源を使っており、READMEは実音源への一般化、大規模検索、商用サービスとの優劣を検証していないと明記している。

## 依存関係

- ニューラルエンコーダーの学習にはNumPyを使用し、ベクトル検索にはQdrantを使用する。音声ファイルの識別にはFFmpegが必要。

## 実行条件

- Python 3.10以降、CPUで実行可能。音声ファイルを識別する場合はFFmpegにPATHを通す。使用する音源には利用権限が必要。合成音源で学習したモデルは商用音楽で検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、ディレクトリ内で仮想環境を作成・有効化して `pip install -e .` を実行する。同梱モデルの評価は `echobench evaluate --out artifacts`。再学習を含む4方式の比較は `OPENBLAS_NUM_THREADS=1 echobench all --out reproduction --steps 150`。Windowsでは先にPowerShellで `$env:OPENBLAS_NUM_THREADS="1"` を設定する。

## 変更履歴

- 2026-12-30: 初回登録

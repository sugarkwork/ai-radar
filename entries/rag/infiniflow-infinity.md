---
name: "Infinity"
genre: "rag"
url: "https://github.com/infiniflow/infinity"
repo: "infiniflow/infinity"
license: "Apache-2.0"
stars: 4805
language: "C++"
created: "2022-07-18"
updated: "2026-12-25"
forks: 465
open_issues: 20
commits_30d: 67
commit_cadence: "daily"
commits_90d: 100
size_kb: 94610
archived: false
flags: ["unverified"]
risk_notes: "README記載のクエリ遅延・QPSは作者側の主張です。README本文には測定条件の詳細がなく、独立した性能検証は確認していません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136500999359488172"]
fetched_at: "2026-12-25T23:18:32.437897+00:00"
---

# Infinity

## 出来ること

- 密ベクトル、疎ベクトル、テンソル、全文、構造化データを扱う検索機能を備え、フィルタリングやRRF・weighted sum・ColBERTによる再ランキングをサポートするとREADMEに記載されています。

## 目的・背景

- 検索、推薦、質問応答、会話型AI、copilot、コンテンツ生成などのLLMアプリケーションやRAG用途向けのデータベースとして紹介されています。

## 依存関係

- READMEは単一バイナリアーキテクチャを「依存関係なし」と説明しています。Dockerでのサーバー起動例と、Pythonクライアント `infinity-sdk==0.7.5` のインストール例も掲載されています。

## 実行条件

- README記載の前提はCPU x86-64-v3（AVX2、BMI2）、Python 3.11以上。OSはLinux、macOS、Windows 10以上（WSL/WSL2）です。WindowsではWSL/WSL2上でのDocker利用手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker例では、Infinityサーバーを起動してから `pip install infinity-sdk==0.7.5` でクライアントを導入し、Python SDKでサーバーに接続してテーブルを作成、データを挿入し、`match_dense` でベクトル検索します。

## 変更履歴

- 2026-12-25: 初回登録

---
name: "NVIDIA DCGM Exporter"
genre: "model-serving"
url: "https://github.com/NVIDIA/dcgm-exporter"
repo: "NVIDIA/dcgm-exporter"
license: "Apache-2.0"
stars: 1973
language: "Go"
created: "2021-08-11"
updated: "2026-12-01"
forks: 378
open_issues: 129
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 9694
archived: false
flags: ["unverified"]
risk_notes: "実際の導入・監視環境での動作は未確認。DCGM ExporterはGPUテレメトリを公開するもので、README上では推論APIの提供やモデル配信機能は説明されていない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138350407323660638"]
fetched_at: "2026-12-31T19:02:31.969534+00:00"
---

# NVIDIA DCGM Exporter

## 出来ること

- NVIDIA Data Center GPU Manager（DCGM）からGPUテレメトリを取得し、Prometheusテキスト形式で公開する。リポジトリにはExporterのソース、コンテナとパッケージのビルド、Helm chart、テスト、Grafanaダッシュボードが含まれる。

## 目的・背景

- GPUのテレメトリをPrometheusで収集・監視するためのExporter。元投稿はGPU serving stackの監視要素として紹介しているが、このリポジトリのREADMEが説明する機能はテレメトリ公開であり、推論APIやモデル配信ではない。

## 依存関係

- READMEはDCGMへの依存を示し、Exporterのリリースに対応したDCGMバージョンで実行するよう案内している。利用可能なパッケージとリモート接続の組み合わせは公式インストールガイドのバージョン互換性情報を参照。

## 実行条件

- GPU、OS、コンテナ実行環境などの具体的な要件は添付READMEには記載されていない。公式インストールガイドに記載された対象環境とバージョン互換性の確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEから公式NVIDIAインストールガイドを参照する。ガイドにはデプロイ、設定、検証、管理、トラブルシューティングが含まれる。READMEだけでは具体的なコマンド手順を特定できない。

## 変更履歴

- 2026-12-31: 初回登録

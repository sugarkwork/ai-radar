---
name: "Shelf"
genre: "model-serving"
url: "https://github.com/kusuriya-labs/shelf"
repo: "kusuriya-labs/shelf"
license: "MIT"
stars: 13
language: "C++"
created: "2026-10-25"
updated: "2026-11-23"
forks: 1
open_issues: 6
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 23442
archived: false
flags: ["unverified"]
risk_notes: "READMEには、記載された性能・実行条件の詳細な検証結果が含まれていない。詳細は案内先のdocsにあるとされるが、この精査では添付README以外を確認していない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/kusurichan_/status/2124777458750947397"]
fetched_at: "2026-11-23T12:20:38.809334+00:00"
---

# Shelf

> 出典の確認日時: 2026-11-23 12:20 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- AMD RDNA4 GPU（R9700）向けの軽量推論エンジン。READMEでは、R9700 1枚で4並列・コンテキストサイズ131072を確保し、DFlash2利用時に実用的な速度で動作すると説明している。性能は配布者の説明であり、この精査では独立に測定していない。

## 目的・背景

- READMEは「実用性を第一目標」としている。対応機能、設計仕様、性能値の正本はリポジトリ内のdocsに置くと案内している。

## 依存関係

- READMEのビルド手順ではCMake、Ninja、ROCm SDKを使い、HIPアーキテクチャにgfx1201を指定している。

## 実行条件

- READMEが対象として明記するGPUはAMD RDNA4のR9700。起動例ではモデルディレクトリ、DFlash2モデルディレクトリ、キャッシュ戦略、最大シーケンス長、KVキャッシュ型、ポートを指定している。対応モデルや各設定の制約は、案内されているdocsをこの精査では確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのクイックスタートに従い、CMakeでReleaseビルドを構成して`cmake --build build --parallel`を実行する。続いて`./build/shelf-server`にモデルディレクトリ等を指定して起動する。READMEではROCm SDKの`rocm-sdk path`コマンドを利用している。

## 変更履歴

- 2026-12-05: 初回登録

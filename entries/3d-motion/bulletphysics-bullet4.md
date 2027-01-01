---
name: "Bullet 4"
genre: "3d-motion"
url: "https://github.com/bulletphysics/bullet4"
repo: "bulletphysics/bullet4"
license: "Apache-2.0"
stars: 15042
language: "C++"
created: "2011-04-12"
updated: "2026-12-31"
forks: 3138
open_issues: 1
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 7651
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べるFable 5.2との連携、およびBullet 4を使った動画制作フローは、提供された公式READMEでは確認できない。Bullet 4は4.0.0-alphaで、APIと例が変更される可能性がある。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/octopusaia/status/2126124094764859827"]
fetched_at: "2027-01-01T09:53:06.035041+00:00"
---

# Bullet 4

## 出来ること

- 剛体、関節ロボット、変形体をCUDAまたはマルチスレッドCPUでシミュレーションするC++物理エンジン。衝突検出、剛体・関節ソルバー、クロスや有限要素法による変形体、シーン照会、サンプルブラウザーを提供する。投稿者はFable 5.2向けの物理機能として紹介しているが、その連携は公式READMEで確認できない。

## 目的・背景

- Bullet 3のGPUパイプラインを基礎に、物理シミュレーション機能やソルバーを提供する。READMEによると、現在は4.0.0-alphaでAPIとサンプルが変更される可能性がある。

## 依存関係

- 既定のビルドにはCMake 3.24以降、C++17コンパイラー、CUDA Toolkitが必要。CUDAなしのCPUビルドも可能。

## 実行条件

- CMakeの単一構成ジェネレーターを使い、リポジトリのルートからビルドする。CPUビルドでは`-DB4_CPU=ON`を指定する。サンプルやPPOのビルドはCMakeオプションで無効化できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CUDAビルド例：`cmake -S . -B build-cuda -DCMAKE_BUILD_TYPE=Release`、`cmake --build build-cuda -j`、`./build-cuda/examples/browser/bullet4_example_browser --sample CartPole`。CPUビルド例は`cmake -S . -B build-cpu -DB4_CPU=ON -DB4_CROSS_PLATFORM_DETERMINISTIC=ON -DCMAKE_BUILD_TYPE=Release`の後、`cmake --build build-cpu -j`を実行する。

## 変更履歴

- 2027-01-01: 初回登録

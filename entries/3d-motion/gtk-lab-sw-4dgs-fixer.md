---
name: "4DGS-Fixer"
genre: "3d-motion"
url: "https://github.com/GTK-LAB-SW/4DGS-Fixer"
repo: "GTK-LAB-SW/4DGS-Fixer"
license: "MIT"
stars: 9
language: "Python"
created: "2026-12-09"
updated: "2026-12-14"
forks: 4
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 4938
archived: false
flags: ["unverified"]
risk_notes: "READMEは提供された範囲で確認。READMEは一部コンポーネントに非商用研究用途の制限があると記載しているため、利用前に各コンポーネントの条件確認が必要。PSNR改善値はREADMEが示す論文結果であり、独立実測ではない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133245776188879291"]
fetched_at: "2026-12-25T20:11:52.522446+00:00"
---

# 4DGS-Fixer

## 出来ること

- 疎な実カメラ映像から動的シーンの4D Gaussian Splattingを初期化し、新規視点の短い映像列を動画拡散モデルで修復した結果を使って反復的に改善する研究実装。

## 目的・背景

- 入力視点が少ないと初期点群に大きな欠損が生じ、仮想カメラ視点での最適化に使える形状情報が不足する問題に対し、各時刻の深度マップを融合した点群で初期化し、実カメラ間の視点列を復元して学習対象に加える構成。

## 依存関係

- READMEの例ではPython 3.10、PyTorch 2.6、CUDA 12.6を使用。CUDA拡張としてsimple_knn、STGSの3チャンネルラスタライザ、vendored gsplat、MMCV opsをビルドする手順がある。生動画の前処理にはCOLMAPと別のPython環境を使う。

## 実行条件

- Linux、NVIDIA GPU、C++コンパイラ、PyTorchビルドと互換性のあるCUDA Toolkitが必要とREADMEに記載。READMEのコマンド例はBashおよびConda環境を前提とする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 依存環境とCUDA拡張を構築し、必要な初期化用重みを用意する。生のNeural3DV動画を使う場合はシーン変換と点群準備を行い、準備済みデータならシーンを確認してベースラインを学習する。改善処理を実行する場合は追加の重みを取得して学習・評価する。

## 変更履歴

- 2026-12-25: 初回登録

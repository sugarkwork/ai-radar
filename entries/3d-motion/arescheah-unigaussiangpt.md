---
name: "UniGaussianGPT"
genre: "3d-motion"
url: "https://github.com/AresCheah/UniGaussianGPT"
repo: "AresCheah/UniGaussianGPT"
license: "MIT"
stars: 69
language: "Python"
created: "2026-11-06"
updated: "2026-12-07"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 2186
archived: false
flags: ["unverified"]
risk_notes: "READMEの入力範囲がシーン構築手順の途中で終わっているため、以降の手順は確認できていません。生成・選択等の機能説明はリポジトリ作者の記載で、独立した動作確認ではありません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Machinedelusion/status/2130348429696004208"]
fetched_at: "2026-12-29T03:24:23.087045+00:00"
---

# UniGaussianGPT

## 出来ること

- READMEによると、3D Gaussianシーンの生成・補完・編集と、Gaussian単位のカテゴリ付与に対応する。カテゴリ付き出力はクラス別の選択、削除、レンダリングに利用できると説明されている。これらは作者の説明で、独立した動作確認は未実施。

## 目的・背景

- 作者は、従来の家具付き部屋のGaussian表現では隠れた面が欠け、Gaussianと家具オブジェクトの対応が分からない課題に対し、空室と家具を別々に表現して3D-FRONTのレイアウトで合成する手法を説明している。

## 依存関係

- README記載の環境はCUDA 12.9、PyTorch 2.8、Python 3.10。gsplat、pytorch3d、Flash Attention、MinkowskiEngineなどをビルドする手順がある。シーン構築にはBlenderProc、Blender 4.2.1、パッチ適用済みPUP 3D-GSが必要とされる。

## 実行条件

- READMEは依存パッケージの一部をソースからビルドするため、GPUを利用可能な状態でビルドするよう案内している。CUDAアーキテクチャ指定、CUDA_HOME設定、MinkowskiEngine向けGCC条件などの注意も記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入手順では、Python 3.10とCUDA Toolkit 12.9のconda環境を作り、PyTorch 2.8.0（cu129）を導入した後、requirements.txtから依存関係をビルドする。続いてFlash Attention v2.8.2とCUDA 12対応のMinkowskiEngineを導入する。データ構築の手順は入力READMEが途中で切れているため、ここでは続きは記載しない。

## 変更履歴

- 2026-12-29: 初回登録

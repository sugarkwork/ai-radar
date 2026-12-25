---
name: "Step1X-3D"
genre: "other"
url: "https://github.com/stepfun-ai/Step1X-3D"
repo: "stepfun-ai/Step1X-3D"
license: "Apache-2.0"
stars: 918
language: "Python"
created: "2025-05-13"
updated: "2025-09-08"
forks: 66
open_issues: 39
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 834589
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133306181796184186"]
fetched_at: "2026-12-25T17:52:09.809695+00:00"
---

# Step1X-3D

## 出来ること

- 画像を入力として、3D形状とテクスチャを段階的に生成するフレームワークです。READMEでは、形状生成にハイブリッドVAE-DiT、テクスチャ生成にSDXLベースのモジュールを使い、形状を条件に複数視点のテクスチャを生成してビュー間の整合性を保つ構成と説明されています。形状モデル、テクスチャモデル、推論コード、学習コードを公開したと記載されています。

## 目的・背景

- READMEによると、3D生成のデータ不足やアルゴリズム上の課題などに対応するため、データ整備、形状・テクスチャの二段階生成、学習・推論用コードとモデルの公開を行う研究フレームワークです。高忠実度や生成結果の品質に関する記述はプロジェクト側の説明であり、ここでは独立評価として扱っていません。

## 依存関係

- README記載の環境構築では、Python 3.10、CUDA 12.4、PyTorch 2.5.1、torchvision 0.20.1、torchaudio 2.5.1、torch-cluster、PyTorch3D、Kaolin 0.17.0を導入し、custom_rasterizerとdifferentiable_rendererをビルドします。詳細は公式READMEの導入手順を参照してください。

## 実行条件

- READMEではCUDA 12.4環境で確認したと説明し、推論時のGPUメモリ使用量を形状モデルとテクスチャモデルの組み合わせごとに27GBまたは29GBと記載しています。これはREADME上の報告値です。OSやGPU機種の詳細は、提示されたREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順は、リポジトリをcloneして移動し、Python 3.10のconda環境を作成、CUDA 12.4向けPyTorch一式とrequirements.txtを導入した後、torch-cluster、PyTorch3D、Kaolinを追加し、step1x3d_texture内のcustom_rasterizerとdifferentiable_rendererをインストールする流れです。提示されたREADME本文は推論スクリプト節の途中で終わっているため、生成コマンドの具体的な手順は確認できません。

## 変更履歴

- 2026-12-25: 初回登録

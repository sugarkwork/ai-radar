---
name: "FluidNet"
genre: "3d-motion"
url: "https://github.com/ohmatheus/FluidNet"
repo: "ohmatheus/FluidNet"
license: "unknown"
stars: 1
language: "Python"
created: "2025-12-09"
updated: "2026-02-19"
forks: 1
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 24267
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値、長時間ロールアウトの安定性、品質評価は作者の報告で、独立検証されていません。公開利用向けに未パッケージで、事前学習済み重みは将来公開予定とされています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2138017211415425421"]
fetched_at: "2026-12-30T19:35:50.314843+00:00"
---

# FluidNet

## 出来ること

- Blender Mantaflowの3D流体シミュレーションを2Dの密度・速度フィールドとエミッター／コライダーマスクに変換して学習データを作成し、UNetで次フレームを予測します。推論モデルはONNX形式で出力され、C++エンジンから実行できます。エンジンには密度注入、力の適用、障害物の配置などの操作機能があるとREADMEに記載されています。

## 目的・背景

- 物理ベースの流体シミュレーターの見た目と、ニューラルネット推論の速度を組み合わせることを目指すプロジェクトです。READMEでは、学習データ生成からC++エンジンでの実行までのパイプラインを説明しています。

## 依存関係

- READMEに記載された主な構成要素は、Blender Mantaflow、PyTorch、ONNX Runtime、OpenGL、GLFW、ImGuiです。詳細な依存関係は各サブディレクトリのREADMEを参照する構成です。

## 実行条件

- READMEによると、現行パイプラインの解像度は128×128です。高解像度のデータ生成と学習には大きな計算時間が必要とされています。公開利用向けのパッケージは未整備で、利用にはビルドシステムの知識が必要と作者は説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに示された流れは、BlenderのヘッドレススクリプトでMantaflowの流体シナリオを生成し、VDB／Alembicを出力、独自ツールで2DのNPZ学習データへ変換し、UNetを学習してONNXへ書き出し、C++エンジンで実行する手順です。具体的なコマンドや各段階の設定は、READMEが案内する engine/README.md、ml/README.md、vdb-tools/README.md に記載されています。

## 変更履歴

- 2026-12-30: 初回登録

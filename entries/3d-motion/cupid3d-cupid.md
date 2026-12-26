---
name: "CUPID: Generative 3D Reconstruction via Joint Object and Pose Modeling"
genre: "3d-motion"
url: "https://github.com/cupid3d/Cupid"
repo: "cupid3d/Cupid"
license: "MIT"
stars: 245
language: "Jupyter Notebook"
created: "2025-10-27"
updated: "2026-10-24"
forks: 10
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 103322
archived: false
flags: ["unverified"]
risk_notes: "READMEではコードとモデルの大部分がMITライセンスとされる一方、一部サブモジュールは異なるライセンスの場合がある。個々のサブモジュールの条件はこのREADME抜粋だけでは確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124344619395600670"]
fetched_at: "2026-12-26T18:35:27.175222+00:00"
---

# CUPID: Generative 3D Reconstruction via Joint Object and Pose Modeling

## 出来ること

- 入力画像からカメラ姿勢を推定し、テクスチャ付きメッシュを再構成して画像との比較レンダーを保存できる。複数オブジェクトではセグメンテーションマスクを使って個別に再構成し、シーン内で整列・合成する。GLBとカメラ情報を出力し、README記載の変換スクリプトで`.blend`シーンに変換する。複数オブジェクトの再構成は非遮蔽オブジェクトが対象。

## 目的・背景

- 単一画像からオブジェクトまたは複数オブジェクトを再構成し、入力画像へ合成できる3Dモデルを作るプロジェクト。READMEは、スケール・配置・照明の変化への頑健性や細かなテクスチャの保持を説明しているが、ここではプロジェクト側の説明として扱う。

## 依存関係

- READMEのセットアップ例はConda環境を作成し、CUDA Toolkitと互換性のあるPyTorch CUDA構成を前提とする。セットアップ例ではPython 3.11、既定のPyTorch 2.4.0とCUDA 12.4、flash-attn等の複数コンポーネントを指定。事前学習モデル`hbb1/Cupid`を使用する。

## 実行条件

- READMEではLinuxのみテスト済みとし、NVIDIA GPUのメモリ16GB以上が必要と記載。A100およびA6000で検証したとの説明がある。Windowsは未テストに近い扱いで、READMEは元リポジトリのissueを参照するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの単一オブジェクト例では、`Cupid3DPipeline.from_pretrained("hbb1/Cupid")`でパイプラインを読み込み、画像をロードして`pipeline.run(image)`を実行する。出力からメッシュとカメラ姿勢を保存し、`python convert_blender.py --meta_file output/metadata.json --output_path output/scene.blend --save_file`でBlenderシーンへ変換する。複数オブジェクト例では画像ごとのマスクを使って各オブジェクトを再構成し、`Aligner`でメッシュを整列・書き出す。

## 変更履歴

- 2026-12-26: 初回登録

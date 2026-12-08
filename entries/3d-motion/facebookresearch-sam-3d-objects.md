---
name: "SAM 3D Objects"
genre: "3d-motion"
url: "https://github.com/facebookresearch/sam-3d-objects"
repo: "facebookresearch/sam-3d-objects"
license: "unknown"
stars: 7822
language: "Python"
created: "2025-09-29"
updated: "2026-06-02"
forks: 929
open_issues: 115
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 274473
archived: false
flags: ["unverified"]
risk_notes: "READMEはコードとチェックポイントをSAM Licenseで提供すると記載していますが、添付資料にライセンス本文はなく、具体的な利用条件は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/0x_rody/status/2130025491423691228"]
fetched_at: "2026-12-08T13:37:14.572717+00:00"
---

# SAM 3D Objects

## 出来ること

- 公式READMEによると、SAM 3D Objectsは単一画像から3D形状・テクスチャ・レイアウトを再構成するモデルです。画像内のマスク対象物を、ポーズ・形状・テクスチャ・レイアウトを含む3Dモデルに変換できます。READMEは、遮蔽や小さな物体を含む自然画像への対応を説明しています。

## 目的・背景

- SAM 3Dのうち、物体の3D再構成を行うモデルです。公式READMEでは、コード、重み、オンラインデモ、ベンチマークを公開したと説明しています。

## 依存関係

- 添付READMEには具体的な依存関係の記載がありません。

## 実行条件

- READMEは、実行前に `doc/setup.md` のセットアップ手順を行うよう案内しています。環境要件の詳細は添付資料から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のクイックスタートでは、セットアップ後に `python demo.py` を実行します。コード例では `notebook` をPythonの検索パスに追加し、`Inference`、`load_image`、`load_single_mask` を読み込みます。`checkpoints/hf/pipeline.yaml` を使って推論器を初期化し、画像とマスクを読み込み、`inference(image, mask, seed=42)` を実行します。出力の `gs` を `splat.ply` に保存します。複数物体の詳細はREADMEから案内されているノートブックを参照します。

## 変更履歴

- 2026-12-08: 初回登録

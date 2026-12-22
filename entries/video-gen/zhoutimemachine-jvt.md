---
name: "JVT: Just Video Transformer"
genre: "video-gen"
url: "https://github.com/ZhouTimeMachine/JVT"
repo: "ZhouTimeMachine/JVT"
license: "unknown"
stars: 58
language: "Python"
created: "2026-11-16"
updated: "2026-11-17"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 828
archived: false
flags: ["unverified"]
risk_notes: "推論・学習の実機動作と生成品質は独立に確認していません。READMEの説明と作者による報告に基づく情報です。READMEの利用条件・ライセンスは取得した内容から確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Machinedelusion/status/2122496692612190432"]
fetched_at: "2026-12-22T11:14:30.406733+00:00"
---

# JVT: Just Video Transformer

## 出来ること

- 動画をピクセル空間で生成するDiT形式のTransformer。READMEには無条件生成、クラス条件付き生成、カメラ条件付き生成が記載され、カメラ条件付き推論にはRGBのみとRGB-disparity同時生成の手順があります。

## 目的・背景

- READMEは、autoencoderなどの追加段階を介さずピクセル空間で動画拡散を行う手法として説明しています。投稿者は、RGB動画とともにdepthを生成してシーン形状を得られると述べています。

## 依存関係

- Python 3.12、ffmpeg 7以上8未満、requirements.txt記載のPythonパッケージ。事前学習済みチェックポイントが必要です。

## 実行条件

- README記載のフルスケール学習にはNVIDIA 80GB GPUが8基必要です。推論のGPU要件は取得したREADME部分では明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、READMEのPreparationに従ってconda環境（Python 3.12）、ffmpeg、requirements.txtを導入して必要なチェックポイントを取得します。RealEstate10KのRGB-disparity推論例は `python evaluation/infer_camctrl.py dataloader.batch_size=1 evaluation=infer_camctrl_joint output_dir=outputs/infer_re10k-rgbd resume=checkpoints/re10k-rgbd.safetensors`。

## 変更履歴

- 2026-12-22: 初回登録

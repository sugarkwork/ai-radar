---
name: "MiniMax H3 Image Edit Toolkit"
genre: "image-gen"
url: "https://github.com/EfimPetelin/MiniMax-H3-Image-Edit-Toolkit"
repo: "EfimPetelin/MiniMax-H3-Image-Edit-Toolkit"
license: "unknown"
stars: 5
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 3811
archived: false
flags: ["unverified"]
risk_notes: "このツールキット自体のライセンスはREADMEに記載がなく、GitHub APIでもunknown。MiniMaxのモデル類とSAM 2.1の重みは別途必要とREADMEに記載されています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2139111928517836824"]
fetched_at: "2027-01-01T22:12:19.784623+00:00"
---

# MiniMax H3 Image Edit Toolkit

## 出来ること

- ComfyUI向けに、画像の編集領域ごとの指示・編集種別・任意の参照画像を設定するVisual Prompt Builderと、生成画像を元画像に位置合わせして合成するSnapbackを提供する。Snapbackはフレーム全体の変化を検出し、編集領域外の影や反射なども合成に残せるとREADMEに説明されている。生成画像、合成結果、マスクを元画像の解像度でPNG保存する。

## 目的・背景

- 編集したい場所と変更内容を指定し、生成結果を元画像の解像度で元画像に合成するComfyUIワークフロー用ツールキット。READMEは、マスクが元画像に似た編集の一部を取りこぼす場合や、大きな意図しない変更が通る場合があると説明し、保存した画像を外部エディターで手動調整する使い方を案内している。

## 依存関係

- READMEによると、ネイティブのMiniMax H3 Image対応ComfyUIビルドが必要。導入時にリポジトリのrequirements.txtをインストールする。MiniMaxのdiffusion model、text encoder、VAEは別途必要。プロンプト拡張にはQwen 3.5、セグメンテーションにはSAM 2.1 Hiera safetensorsを追加できる。

## 実行条件

- ComfyUI/custom_nodesからComfyUIのPython環境を有効にしてリポジトリをcloneし、requirements.txtをインストール後、ComfyUIを再起動する。READMEの例は16 MPで、メモリが限られる場合はRescale to MPを下げるよう案内している。OS別の要件や最低メモリ量はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesで `git clone https://github.com/EfimPetelin/MiniMax-H3-Image-Edit-Toolkit.git`、続けて `cd MiniMax-H3-Image-Edit-Toolkit` と `python -m pip install -r requirements.txt` を実行する。ComfyUI再起動後、clean workflowを開き、必要なモデル重みを所定のフォルダーに配置する。元画像をSource、縮小した作業画像をSource Scaledに接続し、領域ごとに指示を設定してサンプリングする。

## 変更履歴

- 2027-01-01: 初回登録

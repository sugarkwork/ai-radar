---
name: "LocalMesh Engine"
genre: "3d-motion"
url: "https://github.com/Quentincls/localmesh-engine"
repo: "Quentincls/localmesh-engine"
license: "Apache-2.0"
stars: 90
language: "Python"
created: "2026-09-10"
updated: "2026-10-11"
forks: 13
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 19699
archived: false
flags: ["unverified"]
risk_notes: "READMEではWindows/Linux対応を確認できません。8 GB NVIDIA GPUを対象とする説明はありますが、OS別の対応条件は不明です。README記載の時間・画質等の数値は作者の報告で、独立実測ではありません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132792802581082281"]
fetched_at: "2026-12-26T10:25:58.116806+00:00"
---

# LocalMesh Engine

## 出来ること

- 1枚の写真、または同じ対象を撮った4方向の写真からテクスチャ付きGLBを生成する。READMEによると、v1.2では生成後のテクスチャに元写真のピクセルを投影し、写真からよく見える面には写真の色を使い、斜め方向やカメラから見えない面には生成テクスチャを残す。READMEには、4枚の写真を使ったカセット例で表面の59%に写真由来のピクセルが使われ、印刷ラベルが写真と同じように読めたとの作者報告がある。

## 目的・背景

- Microsoft ResearchのTRELLIS.2を基盤に、4方向入力、写真ピクセルのテクスチャ投影、メッシュの破片除去、8 GB GPUを想定した段階的な処理などを加えた生成エンジン。READMEは、印刷文字が生成テクスチャでは正しく再現されない問題に対し、元写真のピクセルを投影する仕組みを説明している。形状が写真から大きくずれる対象では投影が適さないことがあり、その場合は `--no-projection` で生成テクスチャのみを使う、と記載されている。

## 依存関係

- READMEにはTRELLIS.2を基盤とすること、複数視点処理でDepth Anything 3を使うこと、CUDA 12.8とPython 3.12のバッジが記載されている。詳しいインストール条件はREADMEのInstall guideを参照。

## 実行条件

- READMEでは8 GBのNVIDIA GPUを対象とし、生成サービスを介さずローカルで動作すると説明している。Windows/Linuxの対応はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、4枚入力の場合は `python -m localmesh_engine face.png --right right.png --left left.png --back back.png --to out/` を実行する。1枚入力の場合は `python -m localmesh_engine photo.png --to out/`。写真からの投影を無効にするには `--no-projection` を指定する。

## 変更履歴

- 2026-12-26: 初回登録

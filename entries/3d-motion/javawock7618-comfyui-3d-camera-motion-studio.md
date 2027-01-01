---
name: "ComfyUI-3D-Camera-Motion-Studio"
genre: "3d-motion"
url: "https://github.com/javawock7618/ComfyUI-3D-Camera-Motion-Studio"
repo: "javawock7618/ComfyUI-3D-Camera-Motion-Studio"
license: "MIT"
stars: 12
language: "JavaScript"
created: "2026-11-26"
updated: "2026-12-29"
forks: 3
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 14
size_kb: 100
archived: false
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/Phantom_202601/status/2126042726638727338"]
fetched_at: "2027-01-01T00:36:43.831426+00:00"
---

# ComfyUI-3D-Camera-Motion-Studio

## 出来ること

- Three.jsを使ったComfyUI内の3Dビューポートで、GLBモデルや基本図形・手続き型テンプレートを扱える。カメラと3Dオブジェクトの複数キーフレーム、区間ごとのイージング、FOV、変形を編集し、最大2,048フレームの画像列を出力できるとREADMEに記載されている。シーンやGLB素材、キーフレームプリセットのJSON保存・読込にも対応すると説明されている。

## 目的・背景

- READMEでは、軽量なカメラモーション中心の3Dシーン・キーフレームスタジオとして説明され、予演やMiniMax-H3 Ref2VA ControlNetなどの動画生成ワークフローを用途に挙げている。

## 依存関係

- READMEの導入手順では、必要に応じてrequirements.txtからPython要件をインストールする。numpyとPillowはComfyUIに標準で含まれると記載されている。

## 実行条件

- ComfyUIのcustom_nodes/ComfyUI-3D-Camera-Motion-Studioに配置し、ComfyUIを再起動してブラウザーをハードリロードする手順が示されている。READMEはComfyUI Nodes 1.0と2.0への互換性を記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをComfyUI/custom_nodes/ComfyUI-3D-Camera-Motion-Studioへcloneまたは展開し、必要に応じてpip install -r requirements.txtを実行する。ComfyUIを再起動し、ブラウザーをハードリロードする。

## 変更履歴

- 2027-01-01: 初回登録

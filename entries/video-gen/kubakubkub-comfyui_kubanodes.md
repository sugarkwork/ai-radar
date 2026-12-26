---
name: "ComfyUI_KubaNodes"
genre: "video-gen"
url: "https://github.com/kubakubkub/ComfyUI_KubaNodes"
repo: "kubakubkub/ComfyUI_KubaNodes"
license: "GPL-3.0"
flags: ["unverified"]
risk_notes: "READMEではWindows 11、NVIDIA GPU 12 GB（RTX 5070 Ti）でテスト済みとされ、他のシステムは未テストです。"
stars: 18
forks: 3
open_issues: 0
size_kb: 26907
language: "Python"
created: "2026-09-27"
updated: "2026-12-22"
archived: false
commits_30d: 67
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132709741704978855"]
fetched_at: "2026-12-26T10:43:02.224168+00:00"
---

# ComfyUI_KubaNodes

## 出来ること

- 画像を名前付き領域に分け、領域ごとにプロンプトや設定を持たせて生成できます。領域の入力元として色行列、After Effectsのマスク、Illustratorファイル、スケッチ、SAM 3、cryptomatte、3Dモデルが挙げられています。レイヤー合成やキーフレーム・動作・音に合わせたアニメーション、シェーダー、マスク、トラッキング、点群化、タイムライン編集にも対応するとREADMEに記載されています。3DシーンノードはBlenderでFBX・GLB・BLENDファイルを開き、投影視点から clay・depth・ID パスをレンダリングします。

## 目的・背景

- ファサードへのプロジェクションマッピングを主な用途として作られたノード集です。READMEでは、領域は建物以外の画像のマスクからも作成できると説明しています。

## 依存関係

- ComfyUI 0.37.0以降が必要です。追加するパッケージは、未導入の場合のOpenCVと説明されています。3DシーンノードとライトレイヤーにはBlender 4.2以降、動画レイヤーと動画書き出しにはffmpegが必要です。一部ノードには任意の追加パッケージがあります。

## 実行条件

- README記載のテスト環境はWindows 11、NVIDIA GPU 12 GB（RTX 5070 Ti）です。他のシステムは未テストです。ComfyUI Managerから導入して再起動する方法、またはREADME記載のCLI・手動インストール手順があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIで「Workflow → Browse templates → ComfyUI_KubaNodes → 01 regions in 30 seconds」を開いて実行します。続けて「03 director playground」でレイヤーを追加し、領域にクリップして動作を設定して再生します。モデルを使う場合はREADMEのmodels案内にあるKlein 4Bファイルを用意し、「02 one prompt per region」を実行します。

## 変更履歴

- 2026-12-26: 初回登録

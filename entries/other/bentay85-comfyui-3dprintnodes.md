---
name: "ComfyUI-3DPrintNodes"
genre: "other"
url: "https://github.com/bentay85/ComfyUI-3DPrintNodes"
repo: "bentay85/ComfyUI-3DPrintNodes"
license: "MIT"
stars: 7
language: "Python"
created: "2026-12-11"
updated: "2026-12-11"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 34
archived: false
flags: ["unverified"]
risk_notes: "READMEにある約40秒での修復例や形状・色に関する説明は作者の記述で、独立した実測ではありません。胸像向けの前段Remesh手順はREADMEで「Not yet tested end to end」とされています。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2133781806143230349"]
fetched_at: "2026-12-24T10:54:15.006130+00:00"
---

# ComfyUI-3DPrintNodes

## 出来ること

- ComfyUI向けカスタムノードで、メッシュの水密化、リサイズしないマスク付き画像クロップ、テクスチャ色を面ごとの色に変換する実験的なOBJ出力、色なしのバイナリSTL出力などを行う。付属ワークフローは画像からメッシュ生成、修復、UV展開、テクスチャ付与までをつなぐ。

## 目的・背景

- 生成メッシュを3Dプリント用スライサーへ渡すためのノード群。水密化ノードは不正な辺や穴を処理する。OBJ出力では色数や色平滑化、細部の分割を設定でき、STLは形状のみを保存する。

## 依存関係

- ComfyUIのコアノードと同じPython環境に、リポジトリのrequirements.txt記載の依存関係をインストールする。READMEでは水密化処理にPyMeshFixを使用すると説明している。付属ワークフローではMoGe、Pixal3D、Direct3D-V3、UltraTexなどを利用する構成が記載されている。

## 実行条件

- ComfyUIフォルダ（main.pyがある場所）でComfyUIのPython環境を有効にしてインストールする。uvがあれば `uv pip install -r custom_nodes/ComfyUI-3DPrintNodes/requirements.txt`、なければ `python -m pip install -r custom_nodes/ComfyUI-3DPrintNodes/requirements.txt` を実行し、ComfyUIを再起動する。READMEにはOSや必要な各モデルの取得条件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、ComfyUIフォルダから `git clone https://github.com/bentay85/ComfyUI-3DPrintNodes custom_nodes/ComfyUI-3DPrintNodes` を実行し、同じPython環境へrequirements.txtをインストールする。ワークフローを使う場合は `workflows/pixal3d-direct3d-ultratex.json` をユーザーワークフローへコピーするかキャンバスへドロップし、ComfyUIを再起動してLoad Imageで画像を選ぶ。

## 変更履歴

- 2026-12-24: 初回登録

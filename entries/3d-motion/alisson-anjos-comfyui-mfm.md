---
name: "ComfyUI-MFM (Mesh Face Motion)"
genre: "3d-motion"
url: "https://github.com/alisson-anjos/ComfyUI-MFM"
repo: "alisson-anjos/ComfyUI-MFM"
license: "Apache-2.0"
stars: 11
language: "Python"
created: "2026-12-20"
updated: "2026-12-21"
forks: 2
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 644
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明に基づく登録。実用・再現性は未確認。投稿で言及されたMiniMax H3 Ref2VAとの連携やLoRAの容量・効果は添付READMEでは確認できないため、機能説明には含めない。実験的なVLM自動修正ワークフローは作者が未テストと明記している。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Alissonerdx/status/2135062388986540033"]
fetched_at: "2026-12-22T14:08:33.721979+00:00"
---

# ComfyUI-MFM (Mesh Face Motion)

## 出来ること

- 動画の顔をGoogle GNM v4の3D頭部メッシュにフィットし、黒背景や元動画への重ね描画を行う。動画の動きを参照画像に転写し、頭部形状の交換、顔写真のUVテクスチャ化、複数人物の追跡、SAM 3D Bodyの身体と頭部の結合も扱う。

## 目的・背景

- 作者によると、抽出したメッシュは動画モデルやControlNet形式のワークフローのガイドに利用できる。画像への転写では頭部回転、表情、視線を個別に設定できる。元動画の頭部を消してメッシュを重ねる背景復元モードは固定カメラに限られる。

## 依存関係

- ComfyUI側ではnumpyとopencv-pythonを使用し、PyTorchはComfyUIに付属する。GNMフィッターはJAXを使うため別のPython仮想環境が必要。身体結合にはSAM 3D Bodyのチェックポイントが必要。Mesh Pickerの既定はSAM 3.1で、Super SAMを選ぶ場合は対応ノードとモデルを使用する。GNMの重みは初回使用時に取得される。

## 実行条件

- READMEはGNMワーカーの環境作成例にPython 3.12を指定している。既定の仮想環境を使わない場合はMFM_GNM_PYTHONでPythonのパスを指定する。Windowsでは仮想環境のScripts\python.exeを使用する。モデルとキャッシュの保存領域が必要。キャッシュ上限は既定で2 GBで、MFM_CACHE_MAX_GBで変更できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをComfyUI/custom_nodes/にcloneし、ComfyUIのPythonでrequirements.txtをインストールする。
2. `python3.12 -m venv ~/.venvs/gnm_v4` で仮想環境を作り、その環境にrequirements-gnm.txtをインストールする。
3. ComfyUIを再起動する。
4. example_workflowsの`01_extract_face_mesh`をComfyUIにドラッグし、Loadノードで短い動画を指定する。
5. 画像へ動きを転写する場合は`03_retarget_motion_to_image`を開き、動画と参照画像を指定する。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "ComfyUI-FlowHMR"
genre: "3d-motion"
url: "https://github.com/Niutonian/ComfyUI-FlowHMR"
repo: "Niutonian/ComfyUI-FlowHMR"
license: "unknown"
stars: 41
language: "Python"
created: "2026-11-30"
updated: "2026-12-12"
forks: 6
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 4
size_kb: 84851
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、必要なモデルの一部（SMPL-H、VGGT-Omega）には非商用条件があります。各モデルの規約を確認してください。リポジトリのライセンスは不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mapte_fireball/status/2133833061431128152"]
fetched_at: "2026-12-24T18:43:33.476500+00:00"
---

# ComfyUI-FlowHMR

## 出来ること

- ComfyUI上で画像または動画から人物の3D SMPL-Hモーションを再構成し、`.npz`（FBX SDK導入時は`.fbx`も）に保存できます。モーションのプレビュー、入力動画に合わせるカメラ整合、オーバーレイ、4方向のターンアラウンドシート、リグ付きアニメーションGLBの出力にも対応するとREADMEに記載されています。

## 目的・背景

- FlowHMRの人物モーションをComfyUIのノードとして利用するためのパックです。READMEでは、再構成された身体を入力動画上の人物に重ねる用途について、身体を動かすのではなく、キーポイントと動画のカメラ情報から対応するカメラを推定する手順を説明しています。動画の焦点距離は不明で画像対角線から推定するため、画像上で位置が合っても絶対深度はずれる可能性があります。

## 依存関係

- READMEの導入手順ではPythonパッケージのインストール、SAM 3D Bodyの gated Hugging Faceモデルへのアクセスが必要です。移動カメラを使う場合はVGGT-Omegaも必要です。SMPL-HはMANOへの登録とモデル取得が必要で、自動ダウンロードされないと記載されています。初回実行時には約5 GBの重みをダウンロードします。FBX出力にはFBX SDKが必要です。

## 実行条件

- ComfyUIの`custom_nodes/`にリポジトリを配置してPythonパッケージをインストールし、必要なモデルへのアクセスとSMPL-Hモデルの配置を行ってからComfyUIを再起動します。READMEではワークフローを`Workflow → Browse Templates → ComfyUI-FlowHMR → FlowHMR_video_to_motion`から開く手順を示しています。Ollama連携ノードを使う場合は、別途Ollamaの起動とインストール済みVisionモデルが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを`ComfyUI/custom_nodes/`にクローンし、README記載のPythonパッケージをインストールします。
2. gatedモデルへのアクセスを申請してHugging Faceにログインし、MANOからSMPL-Hを取得して指定ディレクトリに配置します。
3. ComfyUIを再起動し、FlowHMRの`FlowHMR_video_to_motion`テンプレートを開いて画像または動画を入力します。初回実行では約5 GBの重みをダウンロードします。

## 変更履歴

- 2026-12-24: 初回登録

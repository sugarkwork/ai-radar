---
name: "VRM InstantHMR"
genre: "3d-motion"
url: "https://github.com/camenduru/VRMInstantHMR"
repo: "camenduru/VRMInstantHMR"
license: "unknown"
stars: 10
language: "JavaScript"
created: "2026-11-11"
updated: "2026-11-14"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 33
size_kb: 5761
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得済みリポジトリ情報でunknown。利用条件は確認できない。READMEに記載された手順・機能の実機での動作や再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/ai_hakase_/status/2121864278013591923"]
fetched_at: "2026-12-18T01:14:57.770474+00:00"
---

# VRM InstantHMR

## 出来ること

- READMEでは、動画またはカメラ映像を入力し、InstantHMRによるリアルタイム3D身体再構成を使ってVRMアバターを動かす小規模な単体アプリと説明されている。ページ上で入力の選択、VRMの読み込み、動作追従、足の接地補正、複数方式のスムージングを設定できる。これらはREADMEの説明であり、独立した実機検証結果ではない。

## 目的・背景

- READMEによると、これはフル版rtmlibアプリの機能を入力からリアルタイムVRM表示に絞った姉妹アプリ。焼き込み処理、音声、2Dフォールバックトラッカーを使わず、ライブ3Dワーカーを唯一の動作ソースとする。

## 依存関係

- README記載のWindows実行環境はPython 3.10以降とfastapi、uvicorn、numpy、opencv-python。別途InstantHMRのチェックアウトと専用環境が必要で、初回利用時にHugging FaceからONNXグラフを取得するとされる。フロントエンドを再ビルドする場合のみNode 18以降が必要。Dockerイメージはモデル等をビルド時に含め、実行時のダウンロードをしない構成と説明されている。

## 実行条件

- READMEのWindows起動手順はInstantHMRAppディレクトリでrun.batを実行する方法、または親リポジトリの.venvからpython -m app.serverを実行する方法。InstantHMRの配置先はINSTANTHMR_DIR、Python実行ファイルはINSTANTHMR_PYTHONで設定できる。Docker利用例ではcamenduru/vrminstanthmrをGPU付きで起動し、GPUがない場合はCPUで動作するが遅くなるとREADMEは説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWindows手順：InstantHMRAppへ移動してrun.batを実行する。Docker Hubの手順：docker run -d --name vrminstanthmr --gpus all -p 8010:8010 camenduru/vrminstanthmr を実行する。Dockerの動画・VRMファイルはコンテナ内に保存され、コンテナ削除時に失われるとREADMEに記載されている。

## 変更履歴

- 2026-12-18: 初回登録

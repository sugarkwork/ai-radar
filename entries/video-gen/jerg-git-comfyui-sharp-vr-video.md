---
name: "ComfyUI-SHARP-VR-Video"
genre: "video-gen"
url: "https://github.com/jerg-git/ComfyUI-SHARP-VR-Video"
repo: "jerg-git/ComfyUI-SHARP-VR-Video"
license: "unknown"
stars: 36
language: "Python"
created: "2026-11-26"
updated: "2026-12-10"
forks: 3
open_issues: 3
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 27
size_kb: 2092
archived: false
flags: ["unverified"]
risk_notes: "READMEはリポジトリ自体のライセンスを明記していません。SHARPモデルにはresearch-onlyの利用条件があり、READMEはLICENSES/APPLE-MODEL-LICENSE.txtの確認を求めています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2126306484908888143"]
fetched_at: "2027-01-02T03:25:27.452383+00:00"
---

# ComfyUI-SHARP-VR-Video

## 出来ること

- 2D動画をApple SHARPとComfyUIで左右並列（SBS）の立体視動画に変換するComfyUIノード。VHS Meta Batch、音声、編集可能なステレオ設定、時間方向のディテール安定化、片目あたり最大4Kのネイティブ再レンダリングに対応するとREADMEに記載されています。奥行き設定、Parallel off-axis投影、固定またはアニメーションするドリー／オービット移動も設定できます。安定化機能は細部の両眼間の揺れを抑えるもので、一般的なカメラ揺れを抑える機能ではないと説明されています。

## 目的・背景

- 2D動画をVR向けのSBS立体視動画へ変換する、独立した実験的forkです。Appleとは提携していないとREADMEに明記されています。

## 依存関係

- CUDA対応PyTorch、WebGL対応ブラウザー、動画入出力用のComfyUI-VideoHelperSuite（VHS）が必要です。サンプルワークフローではUpload/Path切替にImpact PackとRES4LYFも使用します。CuPyは任意の高速化手段として案内されています。RTX向けTensorRTも任意ですが、互換性のあるWindows NVIDIA RTX環境が対象です。

## 実行条件

- ComfyUIのcustom_nodes配下に配置し、ComfyUIのPython環境でrequirements.txtをインストールして再起動します。モデルチェックポイントが既存でなければ公式チェックポイント（約2.7 GB）をダウンロードするとREADMEにあります。変換中はComfyUIのブラウザー画面を開いたまま、表示・非遮蔽・最小化なしにするよう指定されています。TensorRTについてREADMEが試験済みとして挙げる構成はWindows Portable／RTX 5080で、他の環境では調整が必要な場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを`ComfyUI/custom_nodes/ComfyUI-SHARP-VR-Video`へ配置します。2. ComfyUI付属PythonでREADME記載の`pip install -r .../requirements.txt`を実行します。3. ComfyUIを再起動し、ブラウザーをCtrl+F5で更新します。4. サンプルワークフローを開くか、SHARP VR Video Model LoaderとVHS Load VideoのIMAGE／video_infoをSHARP VR Video Batchへ接続します。出力のstereo_frames、audio、fpsをVHS Video Combineへ接続します。長い動画では同一のVHS Meta Batch Managerを各ノードに接続し、16〜32フレーム／チャンクから始めます。まず3〜5フレームで試し、その後フレーム制限を外します。

## 変更履歴

- 2027-01-02: 初回登録

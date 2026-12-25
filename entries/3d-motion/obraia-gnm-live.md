---
name: "GNM Live"
genre: "3d-motion"
url: "https://github.com/obraia/gnm-live"
repo: "obraia/gnm-live"
license: "Apache-2.0"
stars: 8
language: "Python"
created: "2026-12-18"
updated: "2026-12-19"
forks: 1
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 31414
archived: false
flags: ["unverified"]
risk_notes: "速度・精度の数値はREADME記載の作者測定（RTX 4070 Ti SUPER、GNMサンプル映像）で、独立検証は未確認。実用環境での再現性も未確認。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136330843023171789"]
fetched_at: "2026-12-25T12:18:29.549661+00:00"
---

# GNM Live

## 出来ること

- ブラウザでカメラ、動画ファイル、サンプル映像を入力し、顔の3Dメッシュを映像に重ねて表示する。68個のOpenXR表情値をフレームごとに記録し、頭部の回転・移動情報もJSONに保存できる。録画映像はMP4またはWebM、表情値はJSONとCSVで保存する。

## 目的・背景

- 顔の映像から表情値と頭部情報を得て、リグ等へ渡すためのデータを作る用途に使える。GoogleのGNMモデルを利用する非公式プロジェクトで、Googleによる承認・提携を示すものではない。

## 依存関係

- PythonサーバーでGNMのGLR/GMRネットワークをTensorRTで実行し、JAXで結果をフィットする。ブラウザ側はTypeScriptとthree.js。モデル準備ではGNMチェックポイントを取得し、TFLiteからONNXを経てTensorRTエンジンを生成する。

## 実行条件

- README記載の要件はLinux x86-64（ネイティブまたはWSL2）、NVIDIA GPUと最近のドライバー、Python 3.12以上、Node.js 20以上、空き容量約30 GB。カメラ利用はlocalhostまたはHTTPSが必要。TensorRTエンジンは生成時のGPU機種とTensorRTバージョンに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneしてPython仮想環境を作成し、`pip install -r requirements.txt` を実行。次に `python scripts/prepare_models.py` でGNMチェックポイントを取得してTensorRTエンジンを準備し、`cd web && npm ci && npm run build` でWebクライアントをビルドする。最後に `python -m gnm_live.main` を起動し、表示されたローカルアドレスをブラウザで開く。READMEではモデル準備にダウンロード時間を含め約10分としている。

## 変更履歴

- 2026-12-25: 初回登録

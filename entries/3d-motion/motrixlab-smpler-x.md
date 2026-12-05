---
name: "SMPLer-X"
genre: "3d-motion"
url: "https://github.com/MotrixLab/SMPLer-X"
repo: "MotrixLab/SMPLer-X"
license: "unknown"
stars: 1234
language: "Python"
created: "2023-06-07"
updated: "2026-02-12"
forks: 82
open_issues: 53
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 144181
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載が確認できず、利用・再配布条件は不明です。表中のMPEとFPSはREADME記載の値で、独立に検証した結果ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dogahack/status/2124809683550560300"]
fetched_at: "2026-11-24T04:29:20.914592+00:00"
---

# SMPLer-X

> 出典の確認日時: 2026-11-24 04:28 UTC ～ 2026-11-24 04:29 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 画像・動画から人体のポーズと形状を推定するための学習・評価・推論コードと、SMPLer-Xの事前学習済みモデルを提供しています。READMEにはSMPL-Xメッシュの重ね合わせ表示と、動画推論用Dockerの案内もあります。

## 目的・背景

- READMEはSMPLer-Xを「Scaling Up Expressive Human Pose and Shape Estimation」と説明しています。複数のデータセットを使った人体ポーズ・形状推定を扱う研究プロジェクトです。

## 依存関係

- README記載の環境構築ではPython 3.8、PyTorch 1.12.0、torchvision 0.13.0、torchaudio 0.12.0、CUDA Toolkit 11.3、mmcv-full 1.7.1を導入し、requirements.txtとリポジトリ内のmmposeをインストールします。準備手順にはデータセット、SMPL-X・SMPLのボディモデル、ViTPoseおよびmmdetの事前学習済みモデルも挙げられています。各データやモデルの利用条件は個別に確認してください。

## 実行条件

- README記載のDocker推論例はGPUを渡して動画を入力します。配布者はSMPLer-X-H32をベースラインとするDockerをRTX 3090・WSL2（Ubuntu 20.04）でテストしたと述べています。これは配布者の報告であり、独立した動作確認ではありません。READMEのFPS値はTesla V100、batch size 1での平均推論速度と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstall手順に従って環境を作成し依存関係を導入します。動画推論はDocker例に従い、入力・出力フォルダーをマウントして動画名を指定します。利用前に必要なデータセット、ボディモデル、事前学習済み重みを準備してください。

## 変更履歴

- 2026-12-05: 初回登録

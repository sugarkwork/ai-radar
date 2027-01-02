---
name: "NeuMan: Neural Human Radiance Field from a Single Video"
genre: "3d-motion"
url: "https://github.com/apple-aiml-research/ml-neuman"
repo: "apple-aiml-research/ml-neuman"
license: "unknown"
stars: 1283
language: "Python"
created: "2022-07-20"
updated: "2026-09-11"
forks: 143
open_issues: 55
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7151
archived: false
flags: ["unverified"]
risk_notes: "READMEはコードのLICENSE条項を参照していますが、添付資料に条文はありません。SMPL、SMPLify、NeuManデータセット、事前学習モデル、AMASSの利用条件もこのREADME本文だけでは確認できません。利用前に各配布元の条件を確認してください。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2137466085435699455"]
fetched_at: "2027-01-01T22:52:53.945313+00:00"
---

# NeuMan: Neural Human Radiance Field from a Single Video

## 出来ること

- 単一動画から背景シーンとアニメーション可能な人物をNeRFで再構成する参照実装。READMEには、人物の新規視点・新規ポーズのレンダリング、背景付きの新規ポーズ生成、複数人物の合成レンダリング例が掲載されています。これらはREADMEに記載された機能とデモであり、独立した動作検証はしていません。

## 目的・背景

- 背景シーン用と人物用のNeRFを扱う手法の参照実装です。論文「NeuMan: Neural Human Radiance Field from a Single Video」へのリンクとECCV 2022の引用情報がREADMEにあります。

## 依存関係

- READMEの環境構築例はPython 3.7、PyTorch 1.8.0、torchvision 0.9.0、CUDA Toolkit 10.2を含み、fvcore、iopath、nvidiacub、pytorch3d、iglおよび複数のPythonパッケージを列挙しています。RTX 30シリーズ向けCUDA 11.xのPyTorch環境例も記載されています。

## 実行条件

- Conda環境の作成後、デモにはSMPL関連ファイル、NeuManデータセット、事前学習モデルが必要です。READMEではSMPL UV mapの取得に登録が必要と記載されています。AMASSは新規ポーズ生成用の任意データとして案内されています。README記載の依存関係・手順で現在の環境において実行できるかは未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従いConda環境を作成し、必要なSMPLファイルとデータセット・事前学習モデルを配置します。事前学習済み人物モデルの360度レンダリング例は `python render_360.py --scene_dir ./data/bike --weights_path ./out/bike_human/checkpoint.pth.tar --mode canonical_360`。自分の動画を使う場合はREADMEが案内する `preprocess/README.md` を参照します。

## 変更履歴

- 2027-01-02: 初回登録

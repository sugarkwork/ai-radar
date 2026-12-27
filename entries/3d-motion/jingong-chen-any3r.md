---
name: "Any3R: 異なるカメラ形式に対応するフィードフォワード3D再構成"
genre: "3d-motion"
url: "https://github.com/Jingong-Chen/Any3R"
repo: "Jingong-Chen/Any3R"
license: "MIT"
stars: 89
language: "Python"
created: "2026-10-19"
updated: "2026-11-27"
forks: 6
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 134785
archived: false
flags: ["unverified"]
risk_notes: "論文・READMEの説明に基づく登録。実用上の再現性や効果は独立に確認していない。配布重みはREADME記載でFAIR Noncommercial。コードのMITライセンスとは別条件のため、重みの利用条件を確認すること。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131509340767162715"]
fetched_at: "2026-12-27T15:43:36.575717+00:00"
---

# Any3R: 異なるカメラ形式に対応するフィードフォワード3D再構成

## 出来ること

- READMEによると、Any3Rは複数画像から深度、カメラ姿勢、融合点群を一度の推論で推定する。ピンホール、歪みレンズ、魚眼、360°パノラマなどの中心カメラを混在させられ、カメラ種別ではなく各画素の3D視線方向を表すray fieldを入力に使う。PLY点群、GLBシーン、姿勢JSON、深度マップの出力手順が記載されている。README掲載の速度値はRTX 5090での作者側報告で、独立実測ではない。

## 目的・背景

- 通常の画像再構成で扱いにくい異なるレンズ形式・視野角の画像を、共通のray field表現で同じシーンとして再構成することを目的とする、とREADMEは説明している。各画素の視線方向に沿う距離を推定し、魚眼の光軸前方を越える視野にも対応するとしている。

## 依存関係

- READMEの導入例はPython 3.11、PyTorchとtorchvision（CUDA 12.8向けインストール例）、およびパッケージ本体を指定している。GradioデモとGLB出力は`.[demo]`の任意依存として記載。モデル重み4.6 GBは初回利用時にHugging Faceから取得するとREADMEにある。

## 実行条件

- READMEはGPUのbfloat16対応を推奨し、古いGPUではfloat16、CPUでも推論できると記載している。推論例では画像とray mapを用意し、`Any3R.from_pretrained("Jingong/Any3R")`でモデルを読み込む。重み取得を含む実行確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例に沿う手順: リポジトリをcloneし、Python 3.11のconda環境を作成。CUDA環境に合うPyTorch/torchvisionを導入し、`pip install -e .`を実行する。画像とカメラ校正から`prepare_views`でray mapを準備し、`model.infer(views.images, views.rays)`を実行する。CLIでは`python demo.py --images <画像フォルダ> --cameras <cameras.json> --out <出力先>`の形式を案内している。詳細な校正形式はREADMEの`docs/cameras.md`参照。

## 変更履歴

- 2026-12-27: 初回登録

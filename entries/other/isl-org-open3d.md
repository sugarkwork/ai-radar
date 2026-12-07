---
name: "Open3D"
genre: "other"
url: "https://github.com/isl-org/Open3D"
repo: "isl-org/Open3D"
license: "unknown"
stars: 14299
language: "C++"
created: "2016-12-02"
updated: "2026-12-02"
forks: 2665
open_issues: 1390
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 4
size_kb: 615660
archived: false
flags: ["unverified"]
risk_notes: "投稿者は「load, cut, clean and measure a 3d model」と説明していますが、添付READMEで確認できたのは3Dデータ処理アルゴリズムやメッシュ操作の概要、および球メッシュの作成・表示例です。モデルの切断・清掃・計測手順は未確認です。READMEのライセンス記載も確認できず、測定値はunknownです。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/0xKense1/status/2129585502839812117"]
fetched_at: "2026-12-07T09:37:10.334258+00:00"
---

# Open3D

## 出来ること

- 公式READMEによると、Open3Dは3Dデータを扱うソフトウェア向けのライブラリで、3Dデータ構造、処理アルゴリズム、シーン再構成、表面位置合わせ、可視化、PBRレンダリング、PyTorchおよびTensorFlowによる3D機械学習支援、コア操作のGPUアクセラレーションを備え、C++とPythonから利用できます。投稿者はモデルの読み込み・切断・清掃・計測ができると述べていますが、これらの個別手順は添付READMEでは確認できません。

## 目的・背景

- READMEは、3Dデータを扱うソフトウェアの迅速な開発を目的とするオープンソースライブラリと説明しています。

## 依存関係

- READMEには、Pythonでの導入方法としてpipパッケージが記載されています。機械学習機能はPyTorchまたはTensorFlowを利用する旨があります。

## 実行条件

- README記載の事前ビルド済みPythonパッケージは、Ubuntu 20.04以降、macOS 10.15以降、64-bit Windows 10以降に対応し、Python 3.10〜3.14をサポートします。CPU専用のopen3d-cpuはx86_64 Linux向けです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のPython例：`pip install open3d`（または対応環境では`pip install open3d-cpu`）で導入し、`python -c "import open3d as o3d; print(o3d.__version__)"`でバージョンを表示します。球メッシュの生成・法線計算・表示例はREADMEのPython quick startを参照してください。これはモデル切断の手順ではありません。

## 変更履歴

- 2026-12-07: 初回登録

---
name: "RigNet"
genre: "3d-motion"
url: "https://github.com/zhan-xu/RigNet"
repo: "zhan-xu/RigNet"
license: "GPL-3.0"
stars: 1540
language: "Python"
created: "2020-04-23"
updated: "2024-11-04"
forks: 207
open_issues: 28
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4212
archived: false
flags: ["unverified"]
risk_notes: "記載された環境・依存関係・手順はREADMEの説明に基づき、現在の環境での実用性と再現性は未確認。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/Maxdkhye/status/2133592811257676099"]
fetched_at: "2026-12-18T06:16:01.022465+00:00"
---

# RigNet

## 出来ること

- 公式READMEによると、RigNetは三次元キャラクターの関節・骨格構造・スキニングを予測する論文「RigNet: Neural Rigging for Articulated Characters」の実装。学習済みモデルによるquick startを提供する。READMEは実行ごとに結果が多少異なる可能性があると述べ、例と同様の結果が得られるとしている。

## 目的・背景

- READMEは、このリポジトリをSIGGRAPH 2020発表論文のコード実装と説明している。READMEでは、論文からの改良点として関節予測モジュールの事前学習と微調整、微調整時のハイパーパラメータ最適化、スキニング入力特徴への仮想リーフ骨の情報追加を記載している。

## 依存関係

- READMEのUbuntu 22.04向け手順はPython 3.7、PyTorch 1.12.0、torchvision 0.13.0、CUDA Toolkit 11.3、torch-geometric 1.7.2などを指定し、torch-geometric関連の追加パッケージも導入する。Windows 10ではCUDA 10.1でのテストと、Windows用Rtree 0.9.4の導入を記載。

## 実行条件

- READMEはUbuntu 16.04/CUDA 10.0/cuDNN 7.6.3を開発環境として挙げ、Windows 10でもテストしたと記載する。Ubuntu 22.04/CUDA 11.3の更新手順も掲載。quick startには学習済みチェックポイントの取得が必要。独自モデルはリメッシュ後の頂点数を1,000〜5,000にし、*_remesh.objという名前にするよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の環境と依存パッケージを用意し、公式配布の学習済みモデルをダウンロードしてプロジェクト内にcheckpointsフォルダーとして配置する。2. quick_start.pyを確認して実行する。独自モデルを試す場合はメッシュを1,000〜5,000頂点に簡略化し、*_remesh.objと命名する。3. 予測されたリグは*_rig.txtに保存される。OBJとこのファイルをFBXにまとめるには、Maya上で付属のmaya_save_fbx.pyをmayapyで実行する。

## 変更履歴

- 2026-12-18: 初回登録

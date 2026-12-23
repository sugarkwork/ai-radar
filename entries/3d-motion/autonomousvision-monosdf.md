---
name: "MonoSDF"
genre: "3d-motion"
url: "https://github.com/autonomousvision/monosdf"
repo: "autonomousvision/monosdf"
license: "MIT"
flags: ["unverified"]
risk_notes: "README記載の手順は実機で未検証で、実用性・再現性は未確認。必要なGPU性能や全データセットの取得条件はREADMEから確定できない。高解像度手順では、パッチごとの深度と法線を抽出する説明に対して掲載コマンドが2つとも --task depth となっており、法線抽出コマンドは要確認。"
stars: 631
forks: 50
open_issues: 29
size_kb: 28537
language: "Python"
created: "2022-06-02"
updated: "2023-05-07"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135684345080025443"]
fetched_at: "2026-12-23T19:35:39.820997+00:00"
---

# MonoSDF

## 出来ること

-  posed photos（カメラ姿勢が与えられた画像）から暗黙的な表面形状を再構成する手法。READMEの説明では、単眼画像から得た深度・法線手掛かりを再構成の手掛かりと組み合わせ、表面を表すゼロ等値面をメッシュとして抽出できる。性能向上は著者らの説明であり、独立した実測結果としては確認していない。

## 目的・背景

- RGB画像に基づく再構成だけでは曖昧な形状について、単眼画像由来の深度・法線情報を加えて暗黙的表面再構成を行う研究。READMEにはNeurIPS 2022のプロジェクトとして記載されている。

## 依存関係

- READMEのセットアップ手順は、Python 3.8のconda環境、PyTorch・torchvision、CUDA Toolkit 11.3、requirements.txtを使用する。ハッシュエンコーダーは実行時にコンパイルされる。カスタムデータの単眼深度・法線抽出にはOmnidataモデルの事前インストールが必要。

## 実行条件

- READMEの学習例はCUDA_VISIBLE_DEVICESを指定して起動し、単一GPUまたは複数GPUで学習する。必要GPU性能や最小メモリはREADMEに記載されていない。高解像度手順の例は8プロセスを指定しているが、CUDA_VISIBLE_DEVICESには0から8まで9個の番号が記載されているため、実際のGPU割り当ては環境に合わせて確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの基本手順は、リポジトリをcloneし、Python 3.8のconda環境を作成してPyTorch/CUDA Toolkitとrequirements.txtを導入する。続いてデータを準備し、codeディレクトリから training/exp_runner.py を設定ファイルとシーンIDを指定して実行する。DTU scan 65の例では confs/dtu_mlp_3views.conf と scan_id 65 を指定する。コマンドはREADME掲載内容で、実機での実行は未確認。

## 変更履歴

- 2026-12-23: 初回登録

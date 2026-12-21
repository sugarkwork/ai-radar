---
name: "MotionStreamer"
genre: "3d-motion"
url: "https://github.com/zju3dv/MotionStreamer"
repo: "zju3dv/MotionStreamer"
license: "unknown"
stars: 308
language: "Python"
created: "2025-03-24"
updated: "2026-09-15"
forks: 20
open_issues: 22
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 961
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順は実行確認していないため、実用性と再現性は未確認。README本文の取得範囲では推論の実行手順を確認できない。リポジトリのライセンスは提供された情報上unknown。配布済みのHumanML3D・BABEL加工データはREADMEで学術目的のみとされ、AMASSライセンスの確認も求められている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/cutetoxicguy/status/2134589632738136506"]
fetched_at: "2026-12-21T03:06:01.327390+00:00"
---

# MotionStreamer

## 出来ること

- READMEでは、因果的な潜在空間で拡散ベースの自己回帰モデルを使い、テキスト指示から人の動きをストリーミング生成するMotionStreamerを紹介している。READMEによれば、完全なコード、学習コード、チェックポイント、デモ推論コードを公開している。投稿者は、動作生成中に追加指示を与えると、先行する身体動作を引き継いで次の動作へ移れると説明している。この動作の実用性は独立確認していない。

## 目的・背景

- READMEは、ICCV 2025採択の研究としてMotionStreamerを掲載し、Causal TAEを含む学習・評価用コードやチェックポイント、加工済みモーションデータを案内している。投稿では、因果デコーダが既に利用可能な情報からフレームを出力でき、先行動作の文脈を遷移に利用すると説明している。

## 依存関係

- READMEの環境作成手順は `conda env create -f environment.yaml`、続いて `conda activate mgpt`。データ取得手順では `huggingface-cli` を使う。README本文の取得範囲ではenvironment.yamlの依存パッケージ一覧は確認できない。

## 実行条件

- READMEはPython仮想環境をcondaで作成する手順を記載している。学習手順の一部はGPU数を引数に取り、例として8 GPUを示す。推論の具体的な実行条件は、提供されたREADME本文の範囲では確認できない。加工済みHumanML3DおよびBABELデータについて、READMEは学術目的のみとし、AMASSライセンスの確認を求めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の環境準備は `conda env create -f environment.yaml`、`conda activate mgpt`。HumanML3D加工データは `huggingface-cli download --repo-type dataset --resume-download lxxiao/272-dim-HumanML3D --local-dir ./humanml3d_272` で取得し、取得後に `unzip texts.zip` と `unzip motion_data.zip` を実行する。これらのコマンドは実行確認していない。

## 変更履歴

- 2026-12-21: 初回登録

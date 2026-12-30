---
name: "Meloryn"
genre: "other"
url: "https://github.com/whoashish115/meloryn-world"
repo: "whoashish115/meloryn-world"
license: "Apache-2.0"
stars: 16
language: "Python"
created: "2026-12-23"
updated: "2026-12-27"
forks: 1
open_issues: 0
commits_30d: 44
commit_cadence: "daily"
commits_90d: 100
size_kb: 32238
archived: false
flags: ["unverified"]
risk_notes: "FPS、精度、学習時間・費用などの数値はREADME記載の作者報告で、独立実測ではない。README記載の利用条件はApache-2.0。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/Machinedelusion/status/2138117119443153392"]
fetched_at: "2026-12-30T15:45:40.285559+00:00"
---

# Meloryn

## 出来ること

- READMEによると、過去31フレームとプレイヤー入力から次のフレームを生成し、ゲームエンジンに依存せずプレイ画面を描画する2Dプラットフォーマー向け世界モデル。READMEでは180Mパラメータの拡散トランスフォーマーと1.7Mパラメータのパレットトークナイザーを説明している。ウィンドウまたはブラウザーでの再生、実ゲームとの比較、学習および評価のスクリプトが案内されている。性能値は作者のREADME記載。

## 目的・背景

- READMEは、オリジナルの2Dプラットフォーマー「Meloryn」のゲームプレイを、操作条件付きの世界モデル内でシミュレートするプロジェクトとして説明している。

## 依存関係

- READMEのインストール手順はPython仮想環境を作成し、requirements.txtをインストールする。GPU再生ではCUDA版PyTorchを使うよう案内している。

## 実行条件

- READMEの再生例はWindows PowerShell形式。GPU再生にはCUDA版PyTorchを案内。学習についてはRunPod上のH100、またはNVIDIA GPU搭載のLinuxマシンで実行する方法を記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWindows向け例: `git clone https://github.com/whoashish115/meloryn-world`、`cd meloryn-world`、`python -m venv .venv`、`.\\.venv\\Scripts\\pip install -r requirements.txt`。モデル再生は `python play\\play_wm.py --repo whoashish115/Meloryn-S-180M`。

## 変更履歴

- 2026-12-30: 初回登録

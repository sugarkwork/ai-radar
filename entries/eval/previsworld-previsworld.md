---
name: "PrevisWorld"
genre: "eval"
url: "https://github.com/PrevisWorld/PrevisWorld"
repo: "PrevisWorld/PrevisWorld"
license: "unknown"
stars: 187
language: "Python"
created: "2026-12-01"
updated: "2026-12-02"
forks: 5
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 116887
archived: false
flags: ["unverified"]
risk_notes: "READMEではライセンスが確認できず、測定値もunknown。利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/CY160909/status/2129104310906638828"]
fetched_at: "2026-12-06T09:35:27.381725+00:00"
---

# PrevisWorld

## 出来ること

- 公式READMEによると、テキスト・画像・動画のbriefからBlenderシーンを作るエージェントを、3段階の抽象度で評価するベンチマーク。3Dプロキシの構築、プロキシを参照した動画生成、完成動画の評価器を含む。

## 目的・背景

- READMEは、レイアウト・カメラ移動・動き・イベントをアニメーション付き3Dシーンで確認し、そのプロキシ情報を後段の動画生成に渡す制作方法を評価対象として説明している。元投稿者はCodexでBlender上の動き・空間関係・カメラを設計し、予演動画を動画モデルに渡すワークフローを紹介している。これは投稿者の説明であり、独立した動作確認ではない。

## 依存関係

- README記載の導入環境はLinux、Python 3.11以上、FFmpeg 4.4以上、FFprobe、curl。V2Vの証拠画像レンダリングにはTrueTypeフォントが必要。Harbor連携のタスク実行環境はBlender 4.5.3 LTS、Python 3.12以上、Docker、NVIDIA GPUと記載されている。

## 実行条件

- リポジトリのルートで仮想環境を作成・有効化し、requirements.txtをインストールする手順がREADMEにある。任意のRewardKit機能には追加のインストールコマンドが記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux環境で `python -m venv .venv`、`source .venv/bin/activate`、`python -m pip install -r requirements.txt` を実行する。続けてデモ入力を `python clay/scripts/make_demo.py --output runs/demo-input` で作成し、README記載の `clay-eval doctor` などで評価を始める。

## 変更履歴

- 2026-12-06: 初回登録

---
name: "CogVideo & CogVideoX"
genre: "video-gen"
url: "https://github.com/zai-org/CogVideo"
repo: "zai-org/CogVideo"
license: "Apache-2.0"
stars: 13335
language: "Python"
created: "2022-05-29"
updated: "2025-11-04"
forks: 1422
open_issues: 120
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 182687
archived: false
flags: ["unverified"]
risk_notes: "投稿の「完全無料」という主張はREADMEから確認できず、利用料金は不明。READMEはCogVideoX-2BのApache 2.0ライセンス変更を記載しているが、他モデルのライセンス条件はこの資料だけでは確定できない。記載された環境での実用性・再現性は未確認。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/guozi_ai/status/2132061052385046982"]
fetched_at: "2026-12-14T01:39:46.719146+00:00"
---

# CogVideo & CogVideoX

## 出来ること

- 公式READMEではCogVideoXのテキストからの動画生成、動画の続きを生成する機能、画像を入力に使う動画生成が紹介されている。CogVideoX-5B-I2Vは画像とプロンプトを使う画像から動画への生成に対応すると説明されている。

## 目的・背景

- READMEによると、CogVideoXはオープンソースの動画生成モデル系列。CogVideoX-2BおよびCogVideoX-5Bの推論やファインチューニング用のコード・案内を掲載している。

## 依存関係

- Diffusers手順はリポジトリのrequirements.txtをインストールするよう案内している。依存パッケージの個別一覧は、このREADME抜粋では確認できない。

## 実行条件

- SATおよびDiffusersのQuick StartはPython 3.10～3.12を指定している。READMEはCogVideoX-2BをGTX 1080 Tiなどの旧世代GPUで、CogVideoX-5BをRTX 3060などのデスクトップGPUで実行できると述べているが、特定環境での動作は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Diffusersを使う場合、公式READMEはまず `pip install -r requirements.txt` を実行し、その後 `inference/cli_demo.py` の案内に従うよう記載している。SATの場合は `sat/README.md` の手順を参照する。

## 変更履歴

- 2026-12-14: 初回登録

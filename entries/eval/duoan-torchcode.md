---
name: "TorchCode"
genre: "eval"
url: "https://github.com/duoan/TorchCode"
repo: "duoan/TorchCode"
license: "unknown"
stars: 4872
language: "Jupyter Notebook"
created: "2026-03-04"
updated: "2026-07-31"
forks: 442
open_issues: 18
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 614
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は課題数を40問と説明していますが、対象リポジトリのREADMEは41問と記載しています。自動判定については、READMEに数値安定性を判定項目から除外する明示的な記載はないため、相違として扱いません。 元投稿は課題数を40問、READMEは41問と記載しています。READMEのMITバッジだけでは実際のLICENSE条件を確定できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/0xGky/status/2130642367183278088"]
fetched_at: "2026-12-28T12:49:04.390254+00:00"
---

# TorchCode

## 出来ること

- READMEでは、ReLU、Softmax、LayerNorm、MultiHeadAttention、Transformerブロックなどの実装課題を解く練習環境として紹介されています。自動判定、ヒント、参照実装、進捗表示、ノートブックのリセット機能が記載されています。課題数はREADMEで41問とされています。

## 目的・背景

- PyTorchの基本演算子やアーキテクチャを一から実装する練習用リポジトリです。READMEの「Why TorchCode?」では、ホワイトボード上での実装練習を目的として説明しています。

## 依存関係

- READMEにはPython 3.11、PyTorch、Jupyterの記載があります。Standalone Web UIの手順にはFastAPI、uvicorn、Next.js、npmも記載されています。

## 実行条件

- READMEにはDockerイメージ、`make run`、Hugging Face Spaces、Google Colabの利用手順があります。GPU不要との記載もあります。実行確認はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のDocker手順は `docker run -p 8888:8888 -e PORT=8888 ghcr.io/duoan/torchcode:latest` です。ローカルでは `make run` を使う手順も記載されています。

## 変更履歴

- 2026-12-28: 初回登録

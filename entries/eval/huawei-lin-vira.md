---
name: "ViRA"
genre: "eval"
url: "https://github.com/huawei-lin/ViRA"
repo: "huawei-lin/ViRA"
stars: 10
forks: 1
open_issues: 1
size_kb: 690
language: "Python"
created: "2026-11-13"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 2
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2122993225028018672"]
fetched_at: "2026-12-23T22:13:09.343802+00:00"
---

# ViRA

## 出来ること

- ViRA-9B・27Bの画像質問応答、ズームツールを使った推論、ViRA-Benchによる評価、CrossRPOによる学習を扱う。画像の一部だけが異なる対照セットを用い、全画像で正答した割合を評価する。

## 目的・背景

- 画像の細部を読まずに常識から回答する傾向を調べる。著者は最大解像度のViRA-BenchでCrossRPOが63.3%、GRPOが59.3%のセット正解率を得たと報告している。

## 依存関係

- 推論例はvLLMを使用する。学習はverlとvLLMロールアウトを使用する。モデルとデータはHugging Face Hubから取得できるとREADMEに記載されている。

## 実行条件

- READMEの推論例は`.[eval]`をインストールし、vLLMでモデルを起動する。予算は0.5、1、2、4 MPまたはmax（16.8 MP）。27Bを80 GB GPU 1枚で動かす場合の追加設定も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリで `pip install -e ".[eval]"` を実行する。
2. `vllm serve huaweilin/ViRA-9B --served-model-name ViRA-9B --max-model-len 128000 --limit-mm-per-prompt '{"image": 10}' --generation-config vllm` で起動する。
3. `python -m vira.infer --image photo.jpg --budget 1 --question "What does the small sign above the door on the far left show?"` で質問する。選択肢を指定する場合は `--options` を追加する。

## 変更履歴

- 2026-12-23: 初回登録

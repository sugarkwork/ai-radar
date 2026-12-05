---
name: "ttf-conversion"
genre: "model-serving"
url: "https://github.com/oguzeldereli/ttf-conversion"
repo: "oguzeldereli/ttf-conversion"
license: "unknown"
stars: 14
language: "Python"
created: "2026-10-24"
updated: "2026-12-05"
forks: 4
open_issues: 1
commits_30d: 24
commit_cadence: "daily"
commits_90d: 47
size_kb: 229
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2120760006257615321"]
fetched_at: "2026-12-05T18:18:12.312259+00:00"
---

# ttf-conversion

## 出来ること

- READMEによると、Qwen3.5／Qwen3.8の全精度モデルを、行・列スケール付きの三値重み（−1、0、+1）へ変換し、任意で低ランクアダプターや追加桁の残差を扱う。変換処理はこのリポジトリにあり、ttf-coreのモデル構造、レイヤー、カーネルを利用してチェックポイントを作成する。

## 目的・背景

- モデル変換をレイヤー単位でストリーミング実行し、下位の変換済みレイヤーが生成する入力で各レイヤーを較正して丸める。READMEは既定の方法をcentred GPTQと説明する。結果の品質値は作者によるREADME記載の評価であり、独立検証ではない。

## 依存関係

- README記載の要件はttf-core v0.3.0以降、Python 3.11以降、PyTorch 2.13以降。Tritonの三値カーネルを使うためLinuxとNVIDIA GPUが必要。データ準備スクリプトはttf-ternaryにあるため、両リポジトリを取得してインストールする手順が示されている。

## 実行条件

- READMEのクイックスタートはQwen3.5-0.8Bを16 GB GPUで扱う例。12 GB GPUではバッチサイズと累積設定を1×16にするよう記載されている。入力データはQwen語彙のuint32トークン列。Llama形式のチェックポイントでは別モジュールとuint16データを使う旨も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、ttf-ternaryとttf-conversionをcloneし、`pip install -e "ttf-ternary[qwen,data]" -e ttf-conversion`で導入する。続いてQwen3.5-0.8B-Baseを取得し、`prep_wiki.py`と`retok.py`で較正・検証データを準備する。`python -m ttfconv.convert --model $M --data data/qw_train.bin --out runs/q08_conv --ext ttfconv.fold --ext ttfconv.cd:sweeps=1 --ext "ttfconv.adapters:rank=0.2,alt=1,prop=1" --eval wiki@data/qw_val.bin@16@2048`で変換し、READMEの例ではその後`python -m ttf.train`で元モデルをteacherとして回復学習する。これらはREADMEの手順であり、この候補について独立した実行確認は行っていない。

## 変更履歴

- 2026-12-05: 初回登録

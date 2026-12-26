---
name: "i-See-through"
genre: "3d-motion"
url: "https://github.com/atemoyacode-sudo/i-See-through"
flags: ["unverified"]
risk_notes: "READMEは複雑なポーズ、珍しいアクセサリー、非人間の被写体などでパーツを誤認したり、隠れた領域に髪や服の痕跡が残ったりする場合があると記載。出力はリギング前に確認すること。モデル重みにはOpen RAIL++-MおよびOpen RAIL-Mの利用制限があり、利用前にモデルカード、NOTICE、上流規約の確認が必要。"
repo: "atemoyacode-sudo/i-See-through"
stars: 24
forks: 2
open_issues: 0
size_kb: 11593
language: "Python"
created: "2026-12-12"
updated: "2026-12-19"
archived: false
license: "Apache-2.0"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132739937812484531"]
fetched_at: "2026-12-26T10:32:35.752810+00:00"
---

# i-See-through

## 出来ること

- 1枚のキャラクターイラストを編集可能なレイヤーに分け、パーツごとの相対深度マップを生成する。READMEによると、4つのONNXモデルで身体・顔のパーツを予測し、隠れた領域の色を補正して深度を推定する。出力にはPSD、RGBAレイヤー、深度マップ、JSONマニフェストなどが含まれる。

## 目的・背景

- リギング前のワークフロー向けに、キャラクターイラストのレイヤー分離と相対深度推定をローカルCPUで行う。推奨入力は、透明背景の正面向きキャラクター1体。

## 依存関係

- Python 3.11以降、ONNX Runtime。READMEのクイックスタートではプロジェクトを仮想環境にインストールし、別途配布される4つのONNXモデルを配置する。モデル配布物は191.8 MBのZIPとして案内されている。

## 実行条件

- READMEではPython 3.12をApple M5でテストしたと記載。静止画は最大2,000万画素。背景除去は例の実行前に別途行っている。モデルはCPUでローカル実行し、スレッド数を指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: Python 3.11以降を用意し、モデルZIPを取得して展開し、`models/`を`pyproject.toml`と同じ階層に置く。プロジェクトルートで`python3 -m venv .venv`、仮想環境を有効化、`python -m pip install .`を実行する。続けて`i-seethrough --models-dir models --check-models`でモデルを確認し、`i-seethrough examples/violet.png --models-dir models -o out/violet`で処理する。実行ごとに新しい出力ディレクトリを使う。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "pumpfun-bonkfun-bot"
genre: "finance-quant"
url: "https://github.com/chainstacklabs/pumpfun-bonkfun-bot"
repo: "chainstacklabs/pumpfun-bonkfun-bot"
license: "Apache-2.0"
stars: 1124
language: "Python"
created: "2024-09-09"
updated: "2026-12-13"
forks: 381
open_issues: 8
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 45
size_kb: 3288
archived: false
flags: ["unverified"]
risk_notes: "READMEは「Not for production」と明記しています。取引機能は説明されていますが、利益や実運用での有効性が確認されたことを示す根拠ではありません。秘密鍵を扱うため、READMEの詐欺リンクに関する注意も確認してください。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134820145138954668"]
fetched_at: "2026-12-21T03:18:14.418264+00:00"
---

# pumpfun-bonkfun-bot

## 出来ること

- pump.funおよびRaydium LaunchLab上のローンチパッドを監視し、新規コインの購入と設定した戦略に基づく売却を行うSolana取引ボットです。READMEにはlogs、blocks、Geyser gRPC、shredsの4種のリスナー、購入前チェック、複数ポジション、再起動後のポジション復元などが記載されています。PnLはチェーン上の取引情報から算出するとREADMEは説明しています。

## 目的・背景

- READMEは本プロジェクトを学習用コードとし、本番利用向けではないと明記しています。機能説明は作者による記述であり、利益や実運用での有効性を独立に確認したものではありません。

## 依存関係

- READMEの開始手順ではuvをインストールし、Python 3.11以上を用意して`uv sync`と`uv pip install -e .`を実行します。利用にはSolana RPCエンドポイントと取引ウォレットの秘密鍵が必要です。リスナーによりWebSocketエンドポイント、またはGeyserエンドポイントとAPIトークンも必要になります。

## 実行条件

- README記載の前提はPython 3.11以上です。logsリスナーにはWebSocketエンドポイントを使い、GeyserおよびshredsリスナーにはGeyser接続情報を使います。公開RPCではボットの処理に追いつけない場合があるとREADMEは記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順は、uvをインストールし、リポジトリをcloneして`cd pumpfun-bonkfun-bot`、`uv sync`、仮想環境の有効化、`uv pip install -e .`を実行する流れです。`.env.example`を`.env`へコピーしてRPC接続情報とウォレット秘密鍵などを設定し、`bots/`内のYAML設定を選びます。`pump_bot --config bots/bot-sniper-2-logs.yaml`のように起動できます。秘密鍵を設定する前にREADMEのセキュリティ注意を確認してください。

## 変更履歴

- 2026-12-21: 初回登録

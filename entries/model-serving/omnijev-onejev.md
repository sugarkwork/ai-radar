---
name: "OneJev"
genre: "model-serving"
url: "https://github.com/OmniJev/OneJev"
repo: "OmniJev/OneJev"
flags: ["unverified"]
risk_notes: "起動手順と機能説明は公式READMEに基づきますが、実用性と再現性は未確認です。投稿にある「ミリ秒で出力」「GUI自動化や視覚審査に完璧に適合」はREADMEで確認できません。READMEの速度値はH200での著者提示値で、他の環境での性能を示すものではありません。"
stars: 335
forks: 32
open_issues: 0
size_kb: 96452
language: "Python"
created: "2026-09-27"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 33
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135367434991272407"]
fetched_at: "2026-12-22T17:28:15.033443+00:00"
---

# OneJev

## 出来ること

- 公式READMEは、Qwenを基盤とするマルチモーダルSystem One決策モデルと説明しています。スクリーンショット、写真、動画、テキストについて型付きの質問に回答し、確率などの構造化結果を返すとしています。利用可能なモデルサイズとして0.8B、4B、9B、27Bを挙げています。これらは配布元の説明です。

## 目的・背景

- スクリーンショット等を入力し、エージェントのタスク状態について「完了したか」「次に何をするか」「どの程度進んだか」などを型付きの質問として評価する用途を、READMEのAPI例で示しています。

## 依存関係

- Flideを使う例ではPython 3.12、`flide`、`torchvision`をインストールします。READMEはPyTorch 2.6以上、Transformers 5以上も掲示しています。llama.cppバックエンドでは、先にllama.cppをインストールするよう案内しています。

## 実行条件

- READMEのFlide手順はNVIDIA GPU向けです。Docker手順もNVIDIA GPU向けで、ホストにはドライバーが必要と説明されています。llama.cpp手順はGGUFモデル向けで、テキストと画像を扱い、動画にはFlideを使うよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Flideの例: `uv venv -p 3.12 && source .venv/bin/activate`、`uv pip install flide torchvision`、`flide serve --model OmniJev/OneJev1.6-0.8B --port 8000` の順に実行します。起動後、READMEのPython例またはcurl例に従って、`state`、`media`、`questions`を含むJSONをサーバーへ送ります。READMEにはllama.cppおよびDockerの別手順もあります。

## 変更履歴

- 2026-12-22: 初回登録
